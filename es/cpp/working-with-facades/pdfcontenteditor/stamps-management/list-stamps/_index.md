---
title: Listar Sellos en C++
linktitle: Listar Sellos
type: docs
weight: 70
url: /es/cpp/list-stamps/
description: Listar Sellos en C++ con la fachada PdfContentEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Listar Sellos con la PdfContentEditor Fachada
Abstract: Imprimir el número de sellos devueltos para la página 1.
---

Utilizar [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de Referencia de API.

## Enumerar sellos

Imprimir el número de sellos devueltos para la página 1.

1. Cree [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Lea la información del sello de página con [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/).
1. Imprima los resultados o los mensajes de diagnóstico mostrados en el ejemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <drawing/image.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ListStamps(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto stamps = editor->GetStamps(1);
    std::cout << "Stamps on page 1: " << stamps->get_Length() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
