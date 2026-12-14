---
title: Agregar páginas a PDF en C++
linktitle: Agregar páginas a PDF
type: docs
weight: 10
url: /es/cpp/append-pages-to-pdf/
description: Agregar páginas a PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Agregar páginas a PDF con la PdfFileEditor Fachada
Abstract: Agregar la página 1 de sampleFile a inputFile.
---

Utilice [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Agregar páginas a PDF

Agregar la página 1 de sampleFile a inputFile.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Agregar páginas con [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AppendPagesToPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Append(inputFile, MakeArray<String>({sampleFile}), 1, 1, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
