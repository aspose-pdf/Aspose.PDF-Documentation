---
title: Ajouter des pages à PDF en C++
linktitle: Ajouter des pages à PDF
type: docs
weight: 10
url: /fr/cpp/append-pages-to-pdf/
description: Ajouter des pages à PDF en C++ à l’aide de la facade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter des pages à PDF à l’aide de la facade PdfFileEditor
Abstract: Ajouter la page 1 de sampleFile à inputFile.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API originaux.

## Ajouter des pages à PDF

Ajouter la page 1 de sampleFile à inputFile.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Ajouter des pages avec [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/).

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
}
```
