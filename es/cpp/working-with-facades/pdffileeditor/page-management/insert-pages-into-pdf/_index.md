---
title: Insertar páginas en PDF en C++
linktitle: Insertar páginas en PDF
type: docs
weight: 40
url: /es/cpp/insert-pages-into-pdf/
description: Insertar páginas en PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Insertar páginas en PDF con la fachada PdfFileEditor
Abstract: Insertar páginas 1 y 2 de sampleFile después de la página 2 del documento de entrada.
---

Utilizar [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Insertar páginas en PDF

Insertar páginas 1 y 2 de sampleFile después de la página 2 del documento de entrada.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Inserte páginas de origen con [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void InsertPagesIntoPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Insert(inputFile, 2, sampleFile, MakeArray<int32_t>({1, 2}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
