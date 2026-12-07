---
title: Agregar anotación de película en C++
linktitle: Agregar anotación de película
type: docs
weight: 10
url: /es/cpp/add-movie-annotation/
description: Agregar anotación de película en C++ con la fachada PdfContentEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Agregar anotación de película con la fachada PdfContentEditor
Abstract: Crear una anotación de película en la página 1 usando movieFile y el rectángulo de visualización suministrado.
---

Utilice [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Agregar anotación de película

Crear una anotación de película en la página 1 usando movieFile y el rectángulo de visualización suministrado.

1. Cree [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Cree la anotación de película con [PdfContentEditor::CreateMovie()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createmovie/).
1. Guarde el PDF resultante con [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddMovieAnnotation(String inputFile, String movieFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateMovie(Rectangle(80, 500, 220, 120), movieFile, 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
