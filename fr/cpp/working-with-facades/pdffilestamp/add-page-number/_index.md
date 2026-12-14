---
title: Ajouter un numéro de page au PDF en C++
linktitle: Ajouter un numéro de page au PDF
type: docs
weight: 30
url: /fr/cpp/page-number/
description: Ajouter un numéro de page au PDF en C++ à l’aide de la façade PdfFileStamp dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter un numéro de page au PDF à l’aide de la façade PdfFileStamp
Abstract: Ajouter une page # numbering at (300, 20). Add Page # numbering using default positioning. Add Page # numbering at PosBottomRight with all four margins set to 10. Set uppercase Roman numbering, start at 42, and add the page number at PosUpperRight.
---

Utiliser [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence de l’API.

## Ajouter des numéros de page aux coordonnées

Ajouter la numérotation des pages # à (300, 20).

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ajoutez la numérotation des pages avec [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersAtCoordinates(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddPageNumber(u"Page #", 300, 20);
    pdfStamper->Save(outputFile);
}
}
```

## Ajouter les numéros de page par défaut

Ajouter la numérotation des pages à l’aide du positionnement par défaut.

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ajoutez la numérotation des pages avec [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersDefault(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddPageNumber(u"Page #");
    pdfStamper->Save(outputFile);
}
}
```

## Ajouter des numéros de page avec position et marges

Ajouter la numérotation des pages (#) en position coin inférieur droit avec toutes les quatre marges définies à 10.

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ajoutez la numérotation des pages avec [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersWithPositionAndMargins(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddPageNumber(u"Page #", PdfFileStamp::PosBottomRight, 10, 10, 10, 10);
    pdfStamper->Save(outputFile);
}
}
```

## Ajouter des numéros de page en style romain minuscule

Définir une numérotation romaine en lettres majuscules, commencer à 42, et placer le numéro de page en haut à droite.

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez le style de numérotation via [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) à l’aide des valeurs d’exemple.
1. Définissez le numéro de départ via [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) à l’aide des valeurs d’exemple.
1. Ajoutez la numérotation des pages avec [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersWithRomanStyle(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pdfStamper->set_StartingNumber(42);
    pdfStamper->AddPageNumber(u"Page #", PdfFileStamp::PosUpperRight);
    pdfStamper->Save(outputFile);
}
}
```
