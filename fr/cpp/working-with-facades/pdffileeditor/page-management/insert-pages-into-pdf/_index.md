---
title: Insérer des pages dans PDF en C++
linktitle: Insérer des pages dans PDF
type: docs
weight: 40
url: /fr/cpp/insert-pages-into-pdf/
description: Insérer des pages dans PDF en C++ à l’aide de la façade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Insérer des pages dans PDF à l’aide de la façade PdfFileEditor
Abstract: Insérer les pages 1 et 2 du fichier sampleFile après la page 2 du document d’entrée.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ d’origine et les étapes de référence de l’API.

## Insérer des pages dans PDF

Insérer les pages 1 et 2 du fichier sampleFile après la page 2 du document d’entrée.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Insérez des pages sources avec [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/).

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
}
```
