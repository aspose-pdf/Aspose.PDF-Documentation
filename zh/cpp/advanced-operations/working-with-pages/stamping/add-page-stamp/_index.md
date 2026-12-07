---
title: 在 C++ 中添加 PDF 页面印章
linktitle: 页面印章
type: docs
weight: 130
url: /zh/cpp/page-stamps-in-the-pdf-file/
description: 使用 Aspose.PDF for C++ 将另一个 PDF 的第一页作为背景印章应用于目标 PDF 的第一页。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中将源 PDF 页面叠加为背景
Abstract: 了解如何使用 PdfPageStamp 将另一个 PDF 的第一页叠加到目标文档的首页，使用 Aspose.PDF for C++。该印章采用背景模式，并在不插入新页面的情况下添加页面内容。
---

使用 Aspose.PDF for C++ 将另一个 PDF 的第一页作为目标 PDF 首页的背景印章。

## 对另一个 PDF 的页面进行印章

两个 PDF 必须至少包含一页。此操作会覆盖页面内容，而不是向目标文档添加新页面。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 从 pageStampFile 和源页码 1 创建一个 [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/)。
1. 启用背景模式。
1. 在目标第 1 页调用 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
