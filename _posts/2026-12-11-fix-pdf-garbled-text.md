---
date: 2026-12-11 15:30:00+08:00
layout: post
title: "PDF文字乱码问题与修复方法"
categories: 技术随笔
tags:
---

前段时间处理一份 GB/T 150.1~150.4-2024《压力容器》的 PDF。页面显示完全正常，但选中文字复制出来是这样：

```text
!"#!"!
/G21 /G22 /G23
GB／Τ¹50·¹~¹50·４—２0２4
```

不仅中文没有，数字、字母、标点也全是乱的。WPS 里有个“乱码纠正”功能，点一下能恢复；我就想搞清楚它到底做了什么，以及能不能在自己的代码里实现。

## 为什么页面正常，复制出来却是乱码

PDF 里的文字有两套“编码”：

* **显示用的编码**：字体程序里第 N 号字形长什么样，阅读器按这个画出来；
* **复制/搜索用的编码**：`ToUnicode` 表，负责把“第 N 号字形”映射回 Unicode 字符。

页面正常，说明字形轮廓在字体文件里是完整的；复制乱码，说明第二套映射缺失或者不可用。

这份 PDF 的字体来自方正书版（FzBookMaker），字体名和属性大致是：

```text
YHZIZA+FzBookMaker0DlFont0
Type1C
Encoding: Custom
ToUnicode: no
```

更有意思的是，每个字体都是按文档中第一次使用的顺序切出来的子集，glyph 名直接叫 `G21`、`G22`、`G23`…… 比如 `G21` 可能是“中”，也可能是“I”，完全看它在当前子集中排第几。

所以：

* PyMuPDF 可能输出 `!"#`（把字符码当 Unicode）；
* pypdf 可能输出 `/G21 /G22`（直接输出 glyph 名）；
* 有些工具会输出 `犌犅／犜` 这种“形似汉字、语义错误”的字符。

不是解析器有 bug，是文件里根本没有“这个字形对应哪个 Unicode”的信息。

## ToUnicode 存在，但内容是错的

还有一种更隐蔽的情况：字体有 `ToUnicode`，但表里写的是错的。

pdf.js 的 `bad.pdf` 就是这种。它是一篇用方正书版排版的医学论文，字体同样含 `FzBookMaker`。打开看 `ToUnicode`：

```text
<21><23><0021>     ← 汉字字形被映射成 ! " #
<2a><2a><f8ff>     ← 映射到私有区
<2d><2d><00a3>     ← 映射成 £
```

所以 PDFBox、PyMuPDF 提取出来的不是 `!"#` 那种“无映射”的乱码，而是一串看起来像正常字符、但语义完全不对的内容。按“有没有 ToUnicode”来判断，这类文件会被漏掉。

处理办法是**强制重建**：不信任原有 `ToUnicode`，把所有字形重新匹配一遍。后面代码里的 `setForceRepair(true)` 就是干这个的。

## WPS 的“乱码纠正”是怎么回事

WPS 的乱码纠正大体上不是只改 `ToUnicode`，而是：复制时拿到字符码，取对应字形，然后拿字形去字库里反查 Unicode。

* 有嵌入字库的 Unicode 表就直接用；
* 没有就把字形渲染成位图，和本地字库里的字形做匹配，找到相同字形后取出它的 Unicode；
* 或者干脆走 OCR，重新认一遍字。

所以它能“看懂”字形，但不一定把结果写回 PDF。有用户反馈，WPS 纠正后复制正常，但另存为再打开又乱码了。

## 我的思路：把字形和 Unicode 重新对上

既然字形还在，就可以反过来查：把 PDF 里的字形轮廓和参考字体里的字形做比对，找到它对应的 Unicode，再写回 `ToUnicode`。

在 jPDFBox 里实现时，流程大概是这样：

1. 遍历页面和嵌套的 Form XObject，收集所有字体；
2. 用 `PDFTextStripper` 收集每个字体实际用到的字符码；
3. 判断字体是否乱码：没有 `ToUnicode`、映射到 PUA、或者映射成 `G21`、`cid05505` 这类私有名字；如果 `ToUnicode` 存在但内容错误，则走强制重建；
4. 对每个字形，用 PDFBox 取轮廓：

   ```java
   GeneralPath path = vectorFont.getPath(code);
   ```

   栅格化成 32×32 的全特征和 16×16 的粗特征；
5. 和参考字体逐字比对。参考字体提供方正书宋、方正黑体、宋体、黑体、楷体、仿宋、Times、Arial 等；
6. 按字体类型限制候选字符：CJK 字体只比汉字，数字字体只比数字，公式字体比希腊字母和数学符号，标点字体比标点；
7. 再做上下文修正，比如 `0/O`、`1/l/I`、全角/半角、大小写、`。` 和 `°` 的区分；
8. 把结果写成 `ToUnicode` CMap。只加映射，不改页面绘制内容，所以视觉上完全不变。

Java 里大概这样调用：

```java
GarbledTextFixer.Options options = new GarbledTextFixer.Options();
options.addReferenceFont(new File("FangZhengShuSongJianTi-1.ttf"));
options.addReferenceFont(new File("FangZhengHeiTiJianTi-1.ttf"));
options.addReferenceFont(new File("C:/Windows/Fonts/simsun.ttc"));
options.addReferenceFont(new File("C:/Windows/Fonts/times.ttf"));
options.addReferenceFont(new File("C:/Windows/Fonts/timesbd.ttf"));

// 仅当 ToUnicode 存在但内容错误时（如 bad.pdf）
// options.setForceRepair(true);

GarbledTextFixer.Result result =
        GarbledTextFixer.repair(document, options);
document.save("fixed.pdf");
System.out.println(result.toText());
```

B4J 里则是：

```vb
Dim report As String = PDFBox1.RepairGarbledTextWithOverrides( _
    "fixed.pdf", fonts, "overrides.txt")

' ToUnicode 存在但内容错误时
Dim report2 As String = PDFBox1.RepairGarbledTextForce( _
    "fixed.pdf", fonts)
```

## 自动 + 校正字典

纯自动匹配能修好大部分中文和英文，但标题、公式、特殊符号仍会有少量低置信度结果。

修完之后，报告里会列出这些字形：

```text
YHZIZA+FzBookMaker0DlFont0#f6e1a2f2#0x2b  s 0.93 / S 0.94
```

把 key 和正确字符写进一个 UTF-8 文本文件：

```text
YHZIZA+FzBookMaker0DlFont0#f6e1a2f2#0x2b=s
```

再跑一次，就会优先使用校正字典。这相当于把 WPS 的“一键纠正”拆成两步：机器先猜，猜不准的用字典兜底。

## 测试结果

我从原文件里取了一页，删掉字体的 `ToUnicode`，做成一份单页测试 PDF，再用之前手工修好的版本作为标准答案。

| 模式 | 映射 | 低置信度 | 字符准确率 |
|------|------|----------|------------|
| 自动匹配 | 226 / 227 | 23 | 83.48% |
| 自动 + 校正字典 | 227 / 227 | 0 | 100% |

自动模式下的典型错误有：

```text
真值：4） 专用连接件...密封面。b）接管、人孔、手孔...（ ） ； 。
输出：%) 专用连接件...密封面◦b)接管`人孔`手孔... ( ) ; ◦
真值：GB/T150.2
输出：GB⁄T150.2
```

也就是说，即使参考字体就是排版时用的原始字体，**纯自动也不是 100%**。数字 `4` 和 `%`、中文标点和英文标点、`/` 和 `⁄`，这些靠字形只能“长得像”，还得靠上下文或校正表。

整份 30 页的文档加上 5074 条校正字典后，28 页和手工修复版逐字一致，另外 2 页多了一个公式根号附近的字形映射，再加一条 override 就能去掉。

## 另一个测试：bad.pdf

`bad.pdf` 是 pdf.js 的一个旧附件，4 页，一篇《山东医药》的医学论文，字体同样来自方正书版，但 `ToUnicode` 是错的。

强制重建的结果：

```text
pages: 4
fonts scanned: 60, garbled: 60, repaired: 60
codes used: 1556, mapped: 1550, low confidence: 58
time: 约 16 s
```

页面渲染和原文件逐像素一致（最大差值 0）。修复后的正文已经可读：

```text
桡骨远端骨折治疗的研究进展

戚晓阳1,陈志达2,吴进2,陈一心1
(1 南京医科大学鼓楼临床医学院,南京210008;2 厦门大学附属东南医院)

摘要:桡骨远端骨折是临床上最常见的上肢骨折,目前该类骨折的最佳治疗方式仍存在争议。
桡骨远端骨折的治疗包括保守及手术治疗,保守治疗指手法复位联合石膏外固定,手术治疗包括
经皮克氏针闭合复位术%外固定支架固定术%钢板螺钉内固定术...
```

剩下的问题主要是标点和符号：

* 中文顿号 `、`、逗号 `，` 有一部分被识别成 `%`；
* 带圈数字 ①②③ 被识别成 `山`、`"`、`#`；
* 大小写，比如 `AAOS` → `aa0s`，`X线` → `x线`；
* 个别汉字有误。

这类残留和前面的标准 PDF 一样，可以用校正字典补齐。也就是说，**“强制重建”解决的是“有假 ToUnicode”的检测问题，标点/符号的形近歧义仍然存在。**

## 有原始字体是不是就 100%

接近，但不能保证。

拿不到 Unicode 的那部分是字形，所以原始字体非常关键。比如这份文件的正文字体，和我机器上的 `FangZhengShuSongJianTi-1.ttf`、`FangZhengHeiTiJianTi-1.ttf` 几乎完全一致，匹配分数能到 0.999。

但还有几种情况：

* 不同 Unicode 共用同一个轮廓。比如 FZHei 里 `.`（U+002E）和 `．`（U+FF0E）的轮廓完全一样，空格、U+3000 和部分 PUA 字形也共用轮廓，单看形状分不出来；
* 字体版本不同，或者排版时做了长扁字、伪粗体、描边，轮廓会变；
* 图表里的线、方框、菱形、装饰符号本身没有唯一 Unicode，只能按约定给一个字符；
* PDF 里嵌入的子集字体不能当参考字体，因为它本身也没有 cmap，只有 `G21` 这样的私有名字。

如果要做“确定性”的精确修复，可以再加一层：用完整字体的 cmap 建立 `GID → Unicode`，把 PDF 字形轮廓和字体 glyph 轮廓做精确哈希比对，唯一命中就直接取 Unicode。同轮廓多字符的情况仍然要列出来，用上下文或优先级消歧。

## 网上类似的 PDF

这类文件基本都是方正书版/飞腾流程生成的，特征很统一：

* 字体名含 `FzBookMaker`；
* Type1C 子集，`Encoding: Custom`，`ToUnicode: no`；
* 复制出来是 `!"#`、`/G21` 或“犌犅／犜”。

能找公开样例的地方：

* [GB/T 39725-2020《信息安全技术 健康医疗数据安全指南》](https://github.com/user-attachments/files/26529657/GBT.39725-2020.pdf)——MinerU 的 issue 里有作为复现文件的公开附件；
* [pdf.js 的 bad.pdf](https://github.com/mozilla/pdf.js/files/1145277/bad.pdf)——早期 pdf.js 渲染问题附件，PDFBOX-3874 里也确认同类字体，本文第二个测试用的就是它；
* 同系列的 GB/T 150.2/150.3/150.4-2024，大概率也是同一套排版流程；
* 很多用方正书版排版的中文期刊、图书 PDF。

国家标准和期刊 PDF 有版权，拿来做修复测试可以，别随意再分发。

## 方正书版相当于 InDesign 吗

可以这么理解，但只是“角色”上相当。

* **InDesign** 是所见即所得的版面设计工具，画布上直接拖文本框、图片、颜色，适合杂志、画册、广告和多语言版面；
* **方正书版** 更像中文出版领域的 TeX：写“小样文件”，用注解描述字号、字体、行距、版心、表格、公式、书眉、注文，发排生成大样，再输出 PS/PDF；
* 真正更接近 InDesign 的是方正飞腾/方正飞翔这类所见即所得产品；书版偏书刊、标准、教材这种规则固定、批量生产的内容。

| | 方正书版 | InDesign |
|---|---|---|
| 工作方式 | 小样注解、批处理 | 所见即所得、交互式 |
| 强项 | 中文出版规范、书刊/标准/公式/表格 | 图形、色彩、多语言、设计感 |
| 典型用户 | 出版社、期刊社、标准出版机构、排版公司 | 设计公司、广告、杂志 |
| PDF 复制 | 常见缺 ToUnicode | 通常正常 |

## 为什么这类 PDF 这么多

1. **历史惯性**：书版从 80～90 年代起就是中文出版的主流工具，几十年的模板、排版公司和培训体系都在这个生态里。
2. **中文排版规则成熟**：避头尾、标点挤压、注文、书眉、竖排、表格、公式这些细节做得很细，出版社的排版规范往往围绕它建立。
3. **字库和印前生态绑定**：方正字体在中文出版里使用极广，书版 + 方正字库 + 排版公司形成了稳定的生产链。
4. **标准和期刊的固定流程**：GB/T 标准、教材、学报、年鉴、地方志等很多都是排版公司用书版做的，你看到的乱码 PDF 往往来自同一批流程。
5. **PDF 导出方式特殊**：早年走 PS → PDF，字体按子集嵌入、编码自定义，经常没有 `ToUnicode`。对印刷没影响，对复制和搜索就是灾难。
6. **字体版权保护**：方正字体有授权限制，子集字体不带 Unicode 映射，客观上增加了直接复制和二次使用的难度。部分导出设置（例如“GBK 字库全部下载”“下载符号字体”）会直接导致复制乱码。

所以“方正书版 = 一定乱码”不准确。新版书版或调整过导出设置的文件可以正常复制；问题主要集中在旧版本、PS → PDF 流程，以及使用了特殊符号/公式字体的页面。

## 修复软件

计算机辅助图片翻译软件[ImageTrans](https://www.basiccat.org/zh/imagetrans/)已经集成了基于字形匹配的乱码修复功能。

## 参考

* [MinerU issue #4742](https://github.com/opendatalab/MinerU/issues/4742)
* [GB/T 39725-2020 复现附件](https://github.com/user-attachments/files/26529657/GBT.39725-2020.pdf)
* [pdf.js issue #8644](https://github.com/mozilla/pdf.js/issues/8644)
* [pdf.js bad.pdf](https://github.com/mozilla/pdf.js/files/1145277/bad.pdf)
* [PDFBOX-3874](https://issues.apache.org/jira/browse/PDFBOX-3874)
* [WPS: Fix PDF text becoming gibberish when copied and pasted](https://www.wps.com/office-quick-solution/pdf-troubleshooting/how-to-fix-pdf-text-becoming-gibberish-when-copied-and-pasted/)
* [方正书版文件转 PDF 文档两种常用方法使用中应注意的问题](https://www.cjstp.cn/CN/PDF/4561)
* [jPDFBox](https://github.com/xulihang/jPDFBox)

---

*本文由 DeepSeek 整理生成。*
