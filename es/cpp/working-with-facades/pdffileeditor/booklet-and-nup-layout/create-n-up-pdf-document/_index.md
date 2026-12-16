---
title: Crear documento N-Up PDF en C++
linktitle: Crear documento N-Up PDF
type: docs
weight: 10
url: /es/cpp/create-n-up-pdf-document/
description: Crear documento N-Up PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear documento N-Up PDF con la fachada PdfFileEditor
Abstract: Crear salida N-up usando un diseño de 2 por 2. Crear un documento N-up de 2 por 2 e imprimir un mensaje de error si MakeNUp devuelve false.
---

Utilice [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de Referencia de API.

## Crear documento N-up PDF

Crear salida N-up usando un diseño 2 por 2.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Generar salida N-up con [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    nupMaker->MakeNUp(inputFile, outputFile, 2, 2);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## Intentar crear documento N-up PDF

Crear un documento N-up de 2 por 3 y imprimir un mensaje de error si MakeNUp devuelve false.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Generar salida N-up con [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).
1. Imprima los resultados o los mensajes de diagnóstico mostrados en el ejemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    if (!nupMaker->MakeNUp(inputFile, outputFile, 2, 2))
    {
        std::cout << "Failed to create N-Up PDF document." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
