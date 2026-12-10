---
title: 在 C++ 中向 PDF 插入页面
linktitle: 向 PDF 插入页面
type: docs
weight: 40
url: /zh/cpp/insert-pages-into-pdf/
description: 在 C++ 中使用 Aspose.PDF 的 PdfFileEditor 门面向 PDF 插入页面。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 门面向 PDF 插入页面
Abstract: 将 sampleFile 中的第 1 页和第 2 页插入到输入文档第 2 页之后。
---

在此任务中使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。下面的示例保留原始的 C++ 代码和 API 参考步骤。

## 将页面插入 PDF

将 sampleFile 中的第 1 页和第 2 页插入到输入文档第 2 页之后。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/) 插入源页面。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void InsertPagesIntoPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Insert(inputFile, 2, sampleFile, MakeArray<int32_t>({1, 2}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
