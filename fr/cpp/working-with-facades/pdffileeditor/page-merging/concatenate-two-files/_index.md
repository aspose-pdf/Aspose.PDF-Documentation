---
title: Concaténer deux fichiers PDF en C++
linktitle: Concaténer deux fichiers PDF
type: docs
weight: 60
url: /fr/cpp/concatenate-two-files/
description: Concaténer deux fichiers PDF en C++ à l’aide de la facade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Concaténer deux fichiers PDF avec la facade PdfFileEditor
Abstract: Concaténer firstInputFile et secondInputFile dans cet ordre.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence d’API.

## Fusionner des documents PDF

Concaténer firstInputFile et secondInputFile dans cet ordre.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Fusionnez les fichiers d'entrée avec [PdfFileEditor::Concatenate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/concatenate/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Concatenate(MakeArray<String>({firstInputFile, secondInputFile}), outputFile);
}
}
```
