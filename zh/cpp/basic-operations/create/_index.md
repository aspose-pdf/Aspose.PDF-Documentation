---
title: "以编程方式创建 PDF 文档"
linktitle: "创建 PDF"
type: docs
weight: 10
url: /zh/cpp/create-document/
description: "在 C++ 中创建一个 PDF 文档，添加页面和文本，并使用 Aspose.PDF 进行保存。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中生成带有文本的 PDF 页面"
Abstract: "了解如何创建一个 PDF 文档、添加一页，并插入一个包含 Aspose.PDF for C++ 的 TextFragment。示例保存了一个包含“Hello World!”文本的单页文档。"
---

以编程方式创建 PDF 文件，用于生成报告、发票及其他生成的文档。

## 创建带文本的 PDF

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 向文档中添加一页。
1. 创建一个包含“Hello World!”的 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 将文本片段添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
