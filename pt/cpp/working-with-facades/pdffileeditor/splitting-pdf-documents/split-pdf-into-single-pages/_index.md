---
title: Dividir PDF em Páginas Individuais em C++
linktitle: Dividir PDF em Páginas Individuais
type: docs
weight: 30
url: /pt/cpp/split-pdf-into-single-pages/
description: Dividir PDF em Páginas Individuais em C++ com a faceta PdfFileEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dividir PDF em Páginas Individuais com a Faceta PdfFileEditor
Abstract: Dividir o PDF em páginas individuais usando outputFilePattern.
---

Utilize [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e os passos da Referência da API.

## Dividir PDF em páginas individuais

Dividir o PDF em páginas individuais usando outputFilePattern.

1. Crie [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Grave arquivos de páginas individuais com [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfIntoSinglePages(String inputFile, String outputFilePattern)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToPages(inputFile, outputFilePattern);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
