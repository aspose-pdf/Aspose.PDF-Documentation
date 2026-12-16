---
title: Mover sello por ID en C++
linktitle: Mover sello por ID
type: docs
weight: 80
url: /es/cpp/move-stamp-by-id-example/
description: Mover sello por ID en C++ con la fachada PdfContentEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mover sello por ID con la fachada PdfContentEditor
Abstract: Mover sello ID 1 en la página 1 a (200, 200).
---

Utilice [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Mover sello por id

Mover sello ID 1 en la página 1 a (200, 200).

1. Cree [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Mover el sello por identificador con [PdfContentEditor::MoveStampById()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/movestampbyid/).
1. Guarde el PDF resultante con [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveStampById(String inputFile, String outputFile)
{
    auto pdfContentEditor = MakeObject<PdfContentEditor>();

    pdfContentEditor->BindPdf(inputFile);

    int pageId = 1;
    int stampId = 1;
    double x = 200;
    double y = 200;

    pdfContentEditor->MoveStampById(pageId, stampId, x, y);

    pdfContentEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
