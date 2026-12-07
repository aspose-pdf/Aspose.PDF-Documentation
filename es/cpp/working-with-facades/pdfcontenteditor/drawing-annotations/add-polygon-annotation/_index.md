---
title: Agregar anotación de polígono en C++
linktitle: Agregar anotación de polígono
type: docs
weight: 40
url: /es/cpp/add-polygon-annotation/
description: Agregar anotación de polígono en C++ con la fachada PdfContentEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Agregar anotación de polígono con la fachada PdfContentEditor
Abstract: Crear una anotación de polígono en la página 1 usando el arreglo de vértices LineInfo.
---

Use [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Agregar anotación de polígono

Crear una anotación de polígono en la página 1 usando el arreglo de vértices LineInfo.

1. Establezca los vértices y el borde del polígono a través de [LineInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/lineinfo/).
1. Cree [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Cree la anotación de polígono con [PdfContentEditor::CreatePolygon()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createpolygon/).
1. Guarde el PDF resultante con [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/LineInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddPolygonAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto lineInfo = MakeObject<LineInfo>();
    lineInfo->set_BorderStyle(0);
    lineInfo->set_VerticeCoordinate(MakeArray<float>({100, 200, 150, 260, 220, 220, 200, 160}));
    editor->CreatePolygon(lineInfo, 1, Rectangle(90, 150, 150, 120), u"This is polygon annotation");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
