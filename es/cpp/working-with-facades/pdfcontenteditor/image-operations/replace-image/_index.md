---
title: Reemplazar imágenes en PDF en C++
linktitle: Reemplazar imágenes en PDF
type: docs
weight: 30
url: /es/cpp/replace-image/
description: Reemplazar imágenes en PDF en C++ con la fachada PdfContentEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Reemplazar imágenes en PDF con la fachada PdfContentEditor
Abstract: Reemplazar la imagen de índice 1 en la página 1 con imageFile.
---

Utilizar [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de la Referencia de API.

## Reemplazar imagen

Reemplazar la imagen de índice 1 en la página 1 con imageFile.

1. Cree [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Reemplace la imagen seleccionada con [PdfContentEditor::ReplaceImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replaceimage/).
1. Guarde el PDF resultante con [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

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
