---
title: Dividir PDF desde el principio en C++
linktitle: Dividir PDF desde el principio
type: docs
weight: 10
url: /es/cpp/split-pdf-from-beginning/
description: Dividir PDF desde el principio en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dividir PDF desde el principio con la fachada PdfFileEditor
Abstract: Escribir las primeras tres páginas en un nuevo PDF.
---

Usar [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Dividir PDF desde el principio

Escribir las primeras tres páginas en un nuevo PDF.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Escriba el rango de páginas inicial con [PdfFileEditor::SplitFromFirst()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splitfromfirst/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfFromBeginning(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitFromFirst(inputFile, 3, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
