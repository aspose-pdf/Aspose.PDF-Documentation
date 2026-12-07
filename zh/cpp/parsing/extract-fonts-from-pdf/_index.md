---
title: 在 C++ 中检查 PDF 字体
linktitle: 从 PDF 中提取字体
type: docs
weight: 30
url: /zh/cpp/extract-fonts-from-pdf/
description: 使用 Aspose.PDF for C++ 列出 PDF 文档中使用的字体名称。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中列出 PDF 文档使用的字体名称
Abstract: 了解如何使用 Aspose.PDF for C++ 检索 PDF 文档的字体集合。使用 GetAllFonts() 和 FontName 在不导出嵌入字体文件的情况下列出字体名称。
---

使用 Aspose.PDF for C++ 列出 PDF 文档中使用的字体名称。

## 列出文档字体名称

检查文档字体集合并打印每个名称。

示例列出字体名称；它不保存嵌入的字体文件。

1. 将输入 PDF 打开为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 通过文档字体实用程序调用 GetAllFonts()。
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
