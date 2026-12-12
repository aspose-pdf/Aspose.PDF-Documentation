---
title: Ajouter des numéros de page aux PDF en C++
linktitle: Timbres de numéro de page
type: docs
weight: 120
url: /fr/cpp/add-page-number/
description: Ajouter un timbre de numéro de page à la première page PDF ou utiliser des timbres numériques romains sur toutes les pages avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Numéroter les pages PDF avec des timbres décimaux ou romains en C++
Abstract: Découvrez comment ajouter un timbre de numéro de page à la première page PDF avec Aspose.PDF for C++. Un deuxième exemple applique des timbres numériques romains sur toutes les pages.
---

Ajouter un timbre de numéro de page à la première page PDF ou utiliser des timbres numériques romains sur toutes les pages avec Aspose.PDF for C++.

## Numéroter la première page

Seule la première page est timbrée. Le nombre total de pages est inséré dans la chaîne de format.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/) et définir le format en utilisant # comme espace réservé pour la page courante.
1. Définissez la marge inférieure, l'alignement et StartingNumber à 1.
1. Configurez l'état du texte avec Arial à partir de [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Appelez [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) à la page 1.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_Format(String::Format(u"Page # of {0}", document->get_Pages()->get_Count()));
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(1);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    document->get_Pages()->idx_get(1)->AddStamp(pageNumberStamp);
    document->Save(outputFile);
}
```

## Numérotez toutes les pages à l’aide de chiffres romains

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/) avec StartingNumber défini sur 42.
1. Définissez [NumberingStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/numberingstyle/) sur NumeralsRomanUppercase.
1. Configuration de l'alignement, de la marge et de l'état du texte.
1. Appelez [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) pour chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStampRoman(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(42);
    pageNumberStamp->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    for (const auto& page : document->get_Pages()) {
        page->AddStamp(pageNumberStamp);
    }
    document->Save(outputFile);
}
```
