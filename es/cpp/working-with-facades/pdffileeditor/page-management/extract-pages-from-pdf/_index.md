---
title: Extraer páginas de PDF en C++
linktitle: Extraer páginas de PDF
type: docs
weight: 30
url: /es/cpp/extract-pages-from-pdf/
description: Extraer páginas de PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraer páginas de PDF con la fachada PdfFileEditor
Abstract: Extraer páginas en el orden 1, 4, 3.
---

Utilice [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de API.

## Extraer páginas de PDF

Extraer páginas en el orden 1, 4, 3.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Extraiga las páginas seleccionadas con [PdfFileEditor::Extract()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/extract/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractPagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Extract(inputFile, MakeArray<int32_t>({1, 4, 3}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
