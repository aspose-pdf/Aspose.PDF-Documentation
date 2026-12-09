---
title: "C++ 中的基本文本提取"
linktitle: "基础文本提取"
type: docs
weight: 10
url: /zh/cpp/basic-text-extraction/
description: "使用 Aspose.PDF for C++ 从所有页面、第一页或检测到的段落中提取文本。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中提取 PDF 文档、页面和段落文本"
Abstract: "学习如何使用 TextAbsorber 在 Aspose.PDF for C++ 中从所有 PDF 页面或选定页面提取文本。使用 ParagraphAbsorber 检查检测到的段落并收集其文本。"
---

使用 Aspose.PDF for C++ 从所有页面、第一页或检测到的段落中提取文本。

## 从所有页面提取文本

将文档文本收集到一个输出文件中。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建一个 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)。
1. 将吸收器传递给页面集合的 Accept() 方法。
1. 读取吸收器的 Text 属性。
1. 将提取的文本写入输出文件。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
