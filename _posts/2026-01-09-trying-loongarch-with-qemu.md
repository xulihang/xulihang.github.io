---
date: 2026-01-09 16:16:50+08:00
layout: post
title: 基于QEMU测试Loongarch龙架构
categories: 技术随笔
tags: 
---

最近有个公司客户说要在3A6000上运行我们的产品。大一的时候279元买了台龙芯2F的逸珑8089d笔记本，那时还是mips架构的，现在龙芯已经使用新的Loongarch龙架构了。

我看了下网上没有很便宜的整机可以买到，于是就考虑用QEMU来模拟测试环境。

QEMU有两种模式，一种是system，可以模拟整个硬件环境，一种是user，可以直接在自己的环境中执行另一个架构的程序。

## System模式

我们可以直接下载龙芯官方的Loongnix系统的qemu磁盘镜像来启动一个Loongarch的系统。

镜像链接：<https://pkg.loongnix.cn/loongnix/20/isos/Loongnix-20.7.rc1/Loongnix-20.7.rc1.cartoon.gui.loongarch64.en.qcow2>

EFI固件：<https://github.com/loongson/Firmware/blob/main/LoongArchVirtMachine/QEMU_EFI.fd>

然后用以下命令启动：

```
qemu-system-loongarch64 -m 4G -cpu la464-loongarch-cpu -machine virt -smp 4 -bios QEMU_EFI.fd -serial stdio -device virtio-gpu-pci -net nic -net user -device nec-usb-xhci,id=xhci,addr=0x1b -device usb-tablet,id=tablet,bus=xhci.0,port=1 -device usb-kbd,id=keyboard,bus=xhci.0,port=2 -hda Loongnix-20.7.rc1.cartoon.gui.loongarch64.en.qcow2
```

密码是Loongson20。

## User模式

我们需要有一个基本的rootfs，可以用debootstrap构建或者解压现成打包好的版本（[CLFS-for-LoongArch](https://github.com/sunhaiyong1978/CLFS-for-LoongArch)）。


下面是使用debootstrap的方法，测试环境是Debian 14 Testing：

```
sudo apt install debootstrap qemu-user-binfmt binfmt-support debian-ports-archive-keyring
mkdir loongson
sudo debootstrap --arch=loong64 --foreign sid loongson http://mirrors.ustc.edu.cn/debian
sudo cp /usr/bin/qemu-loongarch64 loongson/usr/bin/
sudo mount -t proc proc loongson/proc
sudo mount -t sysfs sys loongson/sys
sudo mount -t devpts devpts loongson/dev/pts
sudo chroot loongson /debootstrap/debootstrap --second-stage
```

## 新旧世界

LoongArch有两套不兼容的软件体系，叫做旧世界和新世界，官方叫ABI 1.0和ABI 2.0。

主要是早期官方维护了一套自己的工具链，接近MIPS的风格，后面接受社区的反馈，融入了开源社区。

一个比较明显的区别是新世界的程序解释器路径是 /lib64/ld-linux-loongarch-lp64d.so.1，而旧世界的程序解释器路径是 /lib64/ld.so.1。


一般比较老的Linux 4.x内核的，麒麟、UOS、Loongnix 20这些是旧世界的系统，社区的Debian、Arch和Loongnix 25是新世界系统。


新世界系统可以通过liblol兼容旧世界系统的软件。不过旧世界兼容新世界就没有那么容易了。


要编译支持某个世界系统的程序，最好是在目标系统编译，或者使用对应的交叉编译工具链。

## 判断一个二进制属于哪个世界

除了看程序解释器路径，最直接的方法是读 ELF 头的 Flags：

```
$ readelf -h libsane-custom_scanner.so.1 | grep Flags
  Flags: 0x3, DOUBLE-FLOAT, OBJ-v0
```

`OBJ-v0` 是 ABI 1.0（旧世界），`OBJ-v1` 是 ABI 2.0（新世界）。再结合 `.comment` 段里的编译器版本和 `readelf -V` 里的 GLIBC 符号版本，基本就能确认编译环境：新世界工具链编出来的程序一般要求 GLIBC_2.36 以上。

## 实际案例：同一份代码，一个能跑一个不能

这次客户要在运行银河麒麟的龙芯机器上使用一个 SANE 扫描仪后端 `libsane-custom_scanner.so.1`。拿到了两份编译产物，目录里的配置文件、图片资源完全一致，但一个能正常识别设备，另一个不行。

对比后差异都在 `.so` 本身：

| 项目 | 能运行 | 不能运行 |
| --- | --- | --- |
| ELF Flags | `0x3`，OBJ-v0（旧世界 ABI 1.0） | `0x43`，OBJ-v1（新世界 ABI 2.0） |
| 编译器 | GCC 8.3.0（Kylin 8.3.0-6.lnd.vec.36.1） | GNU GCC 16.2.0 |
| glibc 符号版本 | GLIBC_2.27 | GLIBC_2.36 |
| NEEDED 依赖 | libsane.so.1、libc.so.6 | 只有 libc.so.6 |
| 调试信息 | DWARF4 | DWARF5 |
| 大小 | 113,592 字节 | 133,200 字节 |

两者导出的 `sane_custom_scanner_*` 接口和重定位类型完全一样，体积差异主要是 `-g` 的调试信息（DWARF4 和 DWARF5）造成的。也就是说源码层面没有问题，区别只在 ABI 世界和 glibc 版本。不能运行的产物没有链接 libsane.so.1，但它也没有引用任何 `sanei_*` 符号，所以这不是失败原因。

原因很直接：能跑的产物是用麒麟/龙芯的旧世界工具链（`Kylin 8.3.0`）编译的，不能跑的是用上游新世界 GCC 16 编译的。银河麒麟龙芯是旧世界系统，加载 OBJ-v1 的库会失败，报错通常是：

```
libsane-custom_scanner.so.1: cannot open shared object file: Exec format error
```

即使 ABI 这一关过了，里面的符号还要求 `GLIBC_2.36`，而旧世界的 glibc 是 2.28 级别，也会报 `version 'GLIBC_2.36' not found`。

在目标机上可以这样确认：

```
readelf -h libsane-custom_scanner.so.1 | grep Flags
ldd -r ./libsane-custom_scanner.so.1
SANE_DEBUG_DLL=255 scanimage -L
```

这个例子说明新旧世界不是改个编译参数就能跨过去的：ABI 标记和 glibc 版本要求都写死在二进制里，只能用目标世界的工具链重新编译。另外，User 模式里用 `debootstrap --arch=loong64` 搭出来的是新世界环境，不能用来验证旧世界的包；要测旧世界，得用 System 模式下的 Loongnix 20 镜像（或麒麟、UOS）。

## 打包成 deb 时的架构名

同一份新世界构建打成 deb，文件名是 `sane-custom-scanner_1.9.9-test_loong64.deb`。在麒麟上执行 `apt install ./xxx.deb` 会报：

```
注意，选中 'sane-custom-scanner:loong64' 而非 './sane-custom-scanner_1.9.9-test_loong64.deb'
...
下列软件包有未满足的依赖关系：
 sane-custom-scanner:loong64 : 依赖: libsane1:loong64 但无法安装它 或
                                       libsane:loong64 (>= 1.0.25) 但无法安装它
E: 无法修正错误，因为您要求某些软件包保持现状，就是它们破坏了软件包间的依赖关系。
```

在 Debian 体系里，新世界的架构名是 `loong64`，旧世界是 `loongarch64`，两者被当成完全不同的架构。apt 会把这份 deb 当成外来架构的包来解析依赖，依赖自动带上 `:loong64`，而系统仓库里只有 `loongarch64` 的 libsane，自然装不上。

用 `dpkg -i` 会更直白：

```
package architecture (loong64) does not match system (loongarch64)
```

需要强调的是，apt 这里报的是“安装门”，不是“运行门”。即使把控制文件里的架构名改成 `loongarch64` 强行装上，只要库本身是 OBJ-v1 + GLIBC_2.36，运行时照样失败。正确做法还是在旧世界系统里重新打包，`debian/control` 写：

```
Architecture: any
Depends: libsane1 | libsane (>= 1.0.25)
```

`dpkg-buildpackage` 会把 `any` 解析成构建机的原生架构，依赖也按 `loongarch64` 解析。打包后可以这样自检：

```
dpkg-deb -f xxx.deb Architecture
dpkg-deb -x xxx.deb /tmp/chk
readelf -h /tmp/chk/usr/lib/loongarch64-linux-gnu/sane/libsane-custom_scanner.so.1 | grep Flags
readelf -V /tmp/chk/usr/lib/loongarch64-linux-gnu/sane/libsane-custom_scanner.so.1 | grep GLIBC
```

架构应该是 `loongarch64`，Flags 是 `OBJ-v0`，GLIBC 最高只应出现 `GLIBC_2.27` 这类旧版本符号。

dpkg 安装时只检查 Architecture 字段和依赖版本，并不解析 ELF，也不看 e_flags。所以“这个包装上去能不能跑”在安装阶段是测不出来的，除非在 postinst 里主动检查：

```
SO=/usr/lib/loongarch64-linux-gnu/sane/libsane-custom_scanner.so.1
if readelf -h "$SO" | grep -q 'OBJ-v1'; then
    echo "该后端是新世界构建，无法在旧世界加载" >&2
    exit 1
fi
```

不过更省事的做法，还是在 CI 或发布流程里用上面的 readelf 命令作为门槛，别把错误世界的包发出去。

## 相关链接

* [请教在x86平台使用qemu运行商业版（旧世界）loongarch64的方法](https://github.com/sunhaiyong1978/CLFS-for-LoongArch/issues/53)
* [旧世界与新世界](https://areweloongyet.com/docs/old-and-new-worlds)
* [基于KVM的新世界运行旧世界闭源软件](https://bbs.loongarch.org/d/335-kvm)


