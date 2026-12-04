---
date: 2026-12-04 16:06:50+08:00
layout: post
title: "x86的Windows上用QEMU仿真运行银河麒麟V10 SP1 龙芯版"
categories: 技术随笔
tags: 
---

手头没有龙芯CPU的电脑，又需要为在龙芯电脑上运行银河麒麟系统的客户提供支持，我们可以使用QEMU，直接在x86电脑上用仿真方式运行整个系统。

## 准备文件

* 官网下载ISO镜像：<https://iso.kylinos.cn/web_pungi/download/cdn/5aVgLwmAlH4Y6CD3uIXP01noizhS8xGE/Kylin-Desktop-V10-SP1-2403-Release-20240506-loongarch64.iso> 可以到官网找更新版本
* 龙芯用的QEMU附件：<https://github.com/loongson/Firmware/blob/SubmitMultiArch/LoongArchVirtMachine/QEMU_EFI.fd>
* 支持Loongarch64的最新版QEMU：<https://qemu.weilnetz.de/w64/qemu-w64-setup-20260422.exe>


## 修改启动参数

用UltraISO修改ISO，修改grub.cfg，添加额外参数`acpi=off console=ttyS0,115200 initcall_blacklist=nct6102_gpio_setup,loongson_ls7a_hwmon_init`：

```
linux /casper/vmlinuz boot=casper quiet splash loglevel=0 audit=0 locale=zh_CN fsck.mode=skip security= live ignore_uuid acpi=off console=ttyS0,115200 initcall_blacklist=nct6102_gpio_setup,loongson_ls7a_hwmon_init
initrd /casper/initrd.img
```

为什么要修改？因为这个针对龙芯3A5000的镜像内核初始化时会无条件探测 NCT6102 Super I/O、LS7A 硬件监控等只在真实主板上存在的芯片。QEMU 没有这些硬件，驱动读回无效值后会触发地址错异常（ADE），导致 PID 1 死亡并 panic。

在完成系统安装后，也同样需要更新boot分区里的/boot/efi/boot/EFI/grub.cfg文件。

## 创建磁盘

```
qemu-img.exe create -f qcow2 kylin_loongarch64.img 80G
```

## 启动虚拟机

```
"G:\Program Files\qemu\qemu-system-loongarch64.exe" -m 4G -cpu la464-loongarch-cpu -smp 4 --accel tcg,thread=multi,tb-size=1024 -M virt -bios QEMU_EFI.fd -rtc base=localtime -display sdl -device virtio-gpu-pci -device nec-usb-xhci -device usb-tablet -device usb-kbd -drive if=virtio,file=kylin_loongarch64.img,id=hd0,format=qcow2,media=disk -device virtio-scsi-pci,id=scsi -drive if=none,file=D:\Downloads\Kylin-Desktop-V10-SP1-2503-Release-20250430-LoongArch64.iso,id=cdrom,media=cdrom -device scsi-cd,drive=cdrom,bus=scsi.0 -netdev user,id=n0,hostfwd=tcp::2223-:22 -device virtio-net-pci,netdev=n0 -serial file:D:\qemu\serial.log
```

## 默认命令行启动

因为是仿真模拟，图形界面速度一般。可以默认启动到命令行：

```
sudo systemctl set-default multi-user.target
```

之后在宿主电脑上用SSH控制。


## 参考

[Windows 上使用 QEMU 安装 loongarch64 架构银河麒麟 V10 SP1 2403 虚拟机](https://blog.csdn.net/weixin_54152328/article/details/168879954)
