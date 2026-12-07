---
title: 在 C++ 中追加页面到 PDF
linktitle: 追加页面到 PDF
type: docs
weight: 10
url: /zh/cpp/append-pages-to-pdf/
description: 使用 Aspose.PDF 中的 PdfFileEditor 外观，在 C++ 中追加页面到 PDF。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 外观追加页面到 PDF
Abstract: 将 sampleFile 中的第 1 页追加到 inputFile。
---

使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) 完成此任务。下面的示例保留原始的 C++ 代码和 API 参考步骤。

## 将页面追加到 PDF

将 sampleFile 中的第 1 页追加到 inputFile。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/) 追加页面。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AppendPagesToPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Append(inputFile, MakeArray<String>({sampleFile}), 1, 1, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
