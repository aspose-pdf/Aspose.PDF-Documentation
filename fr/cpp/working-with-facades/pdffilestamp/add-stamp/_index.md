---
title: Ajouter un timbre à PDF en C++
linktitle: Ajouter un timbre à PDF
type: docs
weight: 40
url: /fr/cpp/add-stamp/
description: Ajouter un timbre à PDF en C++ à l’aide de la facade PdfFileStamp dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter un timbre à PDF à l’aide de la facade PdfFileStamp.
Abstract: Associer une image à un timbre et l’appliquer à l’aide de PdfFileStamp.
---

Utiliser [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) pour cette tâche. Les exemples ci-dessous conservent le code C++ d’origine et les étapes de la référence de l’API.

## Ajouter un cachet au PDF

Associer une image à un timbre et l’appliquer à l’aide de PdfFileStamp.

1. Créez le [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. lier l’entrée PDF avec le [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Appliquez le cachet configuré avec le [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec le [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
}
```
