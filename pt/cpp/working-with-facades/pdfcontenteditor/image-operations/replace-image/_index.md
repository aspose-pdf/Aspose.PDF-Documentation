---
title: Substituir imagens em PDF em C++
linktitle: Substituir imagens em PDF
type: docs
weight: 30
url: /pt/cpp/replace-image/
description: Substituir imagens em PDF em C++ com a fachada PdfContentEditor em Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Substituir imagens em PDF com a fachada PdfContentEditor
Abstract: Substituir o índice de imagem 1 na página 1 pelo arquivo de imagem.
---

Utilize [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e as etapas da Referência da API.

## Substituir imagem

Substituir o índice de imagem 1 na página 1 pelo arquivo de imagem.

1. Crie [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Substitua a imagem selecionada por [PdfContentEditor::ReplaceImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replaceimage/).
1. Salve o PDF resultante com [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ReplaceImage(String inputFile, String imageFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->ReplaceImage(1, 1, imageFile);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
