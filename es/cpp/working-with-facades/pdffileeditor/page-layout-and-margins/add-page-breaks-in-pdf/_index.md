---
title: Agregar saltos de página en PDF en C++
linktitle: Agregar saltos de página en PDF
type: docs
weight: 20
url: /es/cpp/add-page-breaks-in-pdf/
description: Agregar saltos de página en PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Agregar saltos de página en PDF con la fachada PdfFileEditor
Abstract: Insertar un salto de página en la página 1 en la posición especificada por 400.
---

Utilizar [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de API.

## Agregar saltos de página en PDF

Insertar un salto de página en la página 1 en la posición especificada por 400.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Inserte el salto de página con [PdfFileEditor::AddPageBreak()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addpagebreak/).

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
