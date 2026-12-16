---
title: Adicionar Quebras de Página em PDF em C++
linktitle: Adicionar Quebras de Página em PDF
type: docs
weight: 20
url: /pt/cpp/add-page-breaks-in-pdf/
description: Adicionar Quebras de Página em PDF em C++ com a fachada PdfFileEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Adicionar Quebras de Página em PDF com a Fachada PdfFileEditor
Abstract: Inserir uma quebra de página na página 1 na posição especificada por 400.
---

Utilize [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarefa. Os exemplos a seguir mantêm o código original em C++ e as etapas da Referência da API.

## Adicionar quebras de página no PDF

Inserir uma quebra de página na página 1 na posição especificada por 400.

1. Crie [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Insira a quebra de página com [PdfFileEditor::AddPageBreak()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addpagebreak/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageBreaksInPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->AddPageBreak(
        inputFile, outputFile,
        MakeArray<SharedPtr<PdfFileEditor::PageBreak>>({MakeObject<PdfFileEditor::PageBreak>(1, 400)}));
}
} // namespace  Facades::Examples::PDF_FileEditor
```
