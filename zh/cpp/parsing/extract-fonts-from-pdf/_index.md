---
title: "在 C++ 中检查 PDF 的字体"
linktitle: "从 PDF 中提取字体"
type: docs
weight: 30
url: /zh/cpp/extract-fonts-from-pdf/
description: "使用 Aspose.PDF for C++ 列出 PDF 文档中使用的字体名称。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "列出 C++ 文档中使用的 PDF 字体名称"
Abstract: "了解如何使用 Aspose.PDF for C++ 检索 PDF 文档的字体集合。使用 GetAllFonts() 和 FontName 方法列出字体名称，而无需导出嵌入的字体文件。"
---

使用 Aspose.PDF for C++ 列出 PDF 文档中使用的字体名称。

## 列出文档字体名称

检查文档字体集合，并打印每个字体名称。

该示例仅列出字体名称；它不保存嵌入的字体文件。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 通过文档字体工具调用 GetAllFonts() 方法。
1. 遍历 [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) 对象并读取 FontName。
1. 打印每个字体名称。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
