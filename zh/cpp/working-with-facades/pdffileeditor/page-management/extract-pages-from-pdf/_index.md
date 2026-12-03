---
title: 在 C++ 中提取 PDF 页面
linktitle: 提取 PDF 页面
type: docs
weight: 30
url: /zh/cpp/extract-pages-from-pdf/
description: 使用 Aspose.PDF 中的 PdfFileEditor 门面在 C++ 中提取 PDF 页面。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 门面提取 PDF 页面
Abstract: 按顺序 1、4、3 提取页面。
---

使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 从 PDF 中提取页面

按顺序 1、4、3 提取页面。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::Extract()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/extract/) 提取所选页面。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractPagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Extract(inputFile, MakeArray<int32_t>({1, 4, 3}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
