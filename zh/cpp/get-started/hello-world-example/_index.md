---
title: 在 C++ 中创建 Hello World PDF
linktitle: Hello World 示例
type: docs
weight: 20
url: /zh/cpp/hello-world-example/
description: 了解如何使用 Aspose.PDF 在 C++ 中创建 PDF，添加样式化的 Hello, world! 文本到精确坐标，并保存文档。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 逐步 C++ PDF 文本示例
Abstract: 使用 Aspose.PDF for C++ 创建 PDF 页面并在明确坐标处添加样式化的 TextFragment。示例在保存文档之前，应用 Times New Roman 字体、12 磅大小、黄色文字和蓝色背景。
---

本教程展示了如何在 C++ 中使用 Aspose.PDF for C++ 创建 PDF 文档。完整示例创建一个页面，在坐标 (100, 600) 处添加文本 "Hello, world!"，应用 Times New Roman 字体、12 磅字号，并将结果保存为 PDF 文件。

使用此示例作为在桌面、控制台和服务器应用程序中生成 PDF 的起点。它还演示了定位文本以及更改字体和背景属性的基本工作流程。

## 先决条件

- 在您的 C++ 项目中，为 C++ SDK 头文件和库配置 Aspose.PDF for C++。
- 确保在应用运行的环境中提供 Times New Roman 字体。
- 准备一个可写的文件路径用于输出 PDF。

有关项目设置说明，请参阅 [Aspose.PDF for C++ 获取 C++ 安装 ](/pdf/zh/cpp/installation/)。

## 创建 PDF

`SimpleExample` 函数执行以下步骤：

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 添加一个带有 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的新页面。
1. 创建一个带有文本 "Hello, world!" 的 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 使用 [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/) 将片段的位置设置为 (100, 600)。
1. 将字体大小设置为 12，并在 [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 中使用 [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) 查找 Times New Roman。
1. 从 [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/) 设置蓝色背景和黄色前景。
1. 为页面创建一个 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 并使用 [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/) 追加文本。
1. 将文档保存到 `outputFile`，并使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

## C++ 代码示例

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## 运行并验证

将可写的输出路径传递给 `SimpleExample(outputFile)`，运行应用程序并打开生成的 PDF。确认 "Hello, world!" 出现在指定位置，且文本和背景颜色与配置的值相匹配。

## 下一步

- [创建一个包含图像、文本和表格的 PDF](/pdf/zh/cpp/complex-pdf-example/)，通过在单个文档中组合多种内容类型。
- [在 C++ 中创建 PDF 文档 ](/pdf/zh/cpp/working-with-documents/)，以探索更多文档创建选项。
