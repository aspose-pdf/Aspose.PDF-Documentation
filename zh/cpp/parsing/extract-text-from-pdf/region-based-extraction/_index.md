---
title: 基于区域的文本提取（C++）
linktitle: 基于区域的提取
type: docs
weight: 20
url: /zh/cpp/region-based-extraction/
description: 使用 Aspose.PDF for C++ 从页面矩形提取文本并检查提供的段落几何示例。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中提取页面矩形内的 PDF 文本
Abstract: 了解如何使用 Aspose.PDF for C++ 将 PDF 文本提取限制在所选页面的矩形区域。配置 TextSearchOptions 和 LimitToPageBounds，然后使用 TextAbsorber 将该区域的文本写入文件。
---

## 从矩形中提取文本

将提取限制在选定页面上的指定区域。

在页面坐标系中提供有效的页码和矩形。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用提供的 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 创建一个 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) 和 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)。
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
