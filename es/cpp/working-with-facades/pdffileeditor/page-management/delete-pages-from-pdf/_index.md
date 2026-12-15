---
title: Eliminar páginas de PDF en C++
linktitle: Eliminar páginas de PDF
type: docs
weight: 20
url: /es/cpp/delete-pages-from-pdf/
description: Eliminar páginas de PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar páginas de PDF con la fachada PdfFileEditor
Abstract: Eliminar páginas 2 y 4.
---

Utilice [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Eliminar páginas de PDF

Eliminar páginas 2 y 4.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Elimine las páginas seleccionadas con [PdfFileEditor::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/delete/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeletePagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Delete(inputFile, MakeArray<int32_t>({2, 4}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
