---
title: "C++ 中基于区域的文本提取"
linktitle: "基于区域的提取"
type: docs
weight: 20
url: /zh/cpp/region-based-extraction/
description: "从页面矩形区域提取文本，并使用 Aspose.PDF for C++ 检查所提供的段落几何示例。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中提取页面矩形内的 PDF 文本"
Abstract: "学习如何使用 Aspose.PDF for C++ 将 PDF 文本提取限定在所选页面的矩形区域内。配置 TextSearchOptions 和 LimitToPageBounds，然后使用 TextAbsorber 将该区域的文本写入文件。"
---

## 从矩形区域提取文本

将提取范围限定为所选页面上提供的区域。

提供一个有效的页码以及页面坐标系中的矩形区域。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用提供的 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 创建 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) 和 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)。
1. 启用 LimitToPageBounds 并分配搜索选项。
1. 选择 pageNumber 并使用 absorber 调用 Accept()。
1. 将提取的文本写入输出文件。

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
