---
title: Extraire des pages à partir du PDF en C++
linktitle: Extraire des pages à partir du PDF
type: docs
weight: 30
url: /fr/cpp/extract-pages-from-pdf/
description: Extraire des pages à partir du PDF en C++ à l’aide de la facade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraire des pages à partir du PDF à l’aide de la facade PdfFileEditor
Abstract: Extraire les pages dans l’ordre 1, 4, 3.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de référence de l’API.

## Extraire des pages à partir de PDF

Extraire les pages dans l’ordre 1, 4, 3.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Extrayez les pages sélectionnées avec [PdfFileEditor::Extract()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/extract/).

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
}
```
