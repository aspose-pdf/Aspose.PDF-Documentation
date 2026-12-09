---
title: "将页面追加到 C++ 中的 PDF"
linktitle: "将页面追加到 PDF"
type: docs
weight: 10
url: /zh/cpp/append-pages-to-pdf/
description: "在 C++ 中，利用 Aspose.PDF 中的 PdfFileEditor 门面将页面追加到 PDF。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "利用 PdfFileEditor 门面将页面追加到 PDF"
Abstract: "将 sampleFile 中的第 1 页追加到 inputFile。"
---

为此任务使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 将页面追加到 PDF

将 sampleFile 中的第 1 页追加到 inputFile。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 在 [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/) 后追加页面。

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
