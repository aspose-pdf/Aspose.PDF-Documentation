---
title: Extrair Páginas do PDF em C++
linktitle: Extrair Páginas do PDF
type: docs
weight: 30
url: /pt/cpp/extract-pages-from-pdf/
description: Extrair Páginas do PDF em C++ com a fachada PdfFileEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extrair Páginas do PDF com a Fachada PdfFileEditor
Abstract: Extrair páginas na ordem 1, 4, 3.
---

Utilize o [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarefa. Os exemplos a seguir mantêm o código original em C++ e as etapas da Referência da API.

## Extrair páginas do PDF

Extrair páginas na ordem 1, 4, 3.

1. Crie [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Extraia as páginas selecionadas com [PdfFileEditor::Extract()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/extract/).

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
