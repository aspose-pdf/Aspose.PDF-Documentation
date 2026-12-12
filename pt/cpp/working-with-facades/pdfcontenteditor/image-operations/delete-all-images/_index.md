---
title: Excluir todas as imagens do PDF em C++
linktitle: Excluir todas as imagens do PDF
type: docs
weight: 10
url: /pt/cpp/delete-all-images/
description: Excluir todas as imagens do PDF em C++ com a fachada PdfContentEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Excluir todas as imagens do PDF com a Fachada PdfContentEditor
Abstract: Chame DeleteImage() sem argumentos para remover imagens do PDF vinculado.
---

Use [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e as etapas da Referência da API.

## Excluir imagens

Chame DeleteImage() sem argumentos para remover imagens do PDF vinculado.

1. Crie [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Exclua as imagens com [PdfContentEditor::DeleteImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteimage/).
1. Salve o PDF resultante com [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteImages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteImage();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
