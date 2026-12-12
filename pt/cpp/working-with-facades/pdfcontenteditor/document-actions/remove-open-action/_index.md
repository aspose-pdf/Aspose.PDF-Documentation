---
title: Remover Ação de Abertura em C++
linktitle: Remover Ação de Abertura
type: docs
weight: 30
url: /pt/cpp/remove-open-action/
description: Remover Ação de Abertura em C++ com a fachada PdfContentEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remover Ação de Abertura com a Fachada PdfContentEditor
Abstract: Remover a ação de abertura do documento.
---

Use [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e os passos da Referência da API.

## Remover ação de abertura

Remover a ação de abertura do documento.

1. Crie [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Remova a ação de abertura com [PdfContentEditor::RemoveDocumentOpenAction()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/removedocumentopenaction/).
1. Salve o PDF resultante com [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveOpenAction(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveDocumentOpenAction();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
