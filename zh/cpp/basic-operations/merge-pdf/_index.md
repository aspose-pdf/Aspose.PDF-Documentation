---
title: "在 C++ 中合并 PDF 文件"
linktitle: "合并 PDF 文件"
type: docs
weight: 50
url: /zh/cpp/merge-pdf/
description: "在 C++ 中通过在 Aspose.PDF 后附加页面，将两个 PDF 文件合并为一个文档。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中通过附加页面合并两个 PDF 文档"
Abstract: "了解如何使用 Aspose.PDF for C++ 合并两个 PDF 文件：打开两个文档，将第二个文档的页面附加到第一个文档中，然后保存合并后的 PDF。"
---

通过附加其页面集合，将相关的 PDF 文件合并为一个文档。

## 合并两个 PDF 文档

1. 将两个输入文件分别作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象打开。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 将第二个文档的页面追加到第一个文档中。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
