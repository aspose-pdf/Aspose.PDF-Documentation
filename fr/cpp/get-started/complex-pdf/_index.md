---
title: Créer un PDF contenant des images, du texte et un tableau en C++
linktitle: Création d’un PDF complexe
type: docs
weight: 30
url: /fr/cpp/complex-pdf-example/
description: Construire un PDF contenant une image, un titre stylisé et un paragraphe, ainsi qu’un tableau à deux colonnes à l’aide de Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combiner des images, du texte stylisé et des tableaux dans un PDF C++
Abstract: Créer un PDF comportant une image, un titre centré, un texte descriptif et un horaire formaté à l’aide de Aspose.PDF for C++. L’exemple configure les bordures du tableau, les espacements des cellules, les couleurs des en-têtes et dix lignes d’heures de départ d’exemple.
---

La fonction ComplexExample combine une image, un titre, un texte descriptif et un tableau à deux colonnes dans un nouveau PDF. Son en-tête sur les ferries et ses heures de départ constituent un contenu d’exemple.

Configurez le Aspose.PDF for C++ et rendez Arial, Times New Roman et Helvetica disponibles. Fournissez un chemin d’image en tant que imageFile et un chemin PDF inscriptible en tant que outputFile.

## Créer le contenu du document

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Ajoutez imageFile avec [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) en utilisant le [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830).
1. Créez un titre [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) en Arial à 24 points, aligné au centre, à la position source (130, 720).
1. Ajoutez le titre à la collection de pages [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/).
1. Créez la description [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) en Times New Roman, taille 14 points, alignée à gauche, puis l’ajouter à la page.
1. Créez un [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) comportant deux colonnes, chacune large de 200 unités.
1. Configurez les bordures des cellules et des tableaux avec [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/),, en appliquant une marge intérieure de [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), et en définissant la police par défaut des cellules via [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Ajoutez une ligne d’en-tête via [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/) contenant les cellules « Departs City » et « Departs Island », avec un fond gris et un texte WhiteSmoke.
1. Ajoutez dix lignes de données via [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) et [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/),, en commençant à 06:00 et en avançant de 30 minutes après chaque cellule.
1. Ajoutez le tableau à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le PDF avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

Après l'exécution de ComplexExample(imageFile, outputFile), inspecter le PDF enregistré pour vérifier le positionnement de l’image, la mise en forme du texte et la disposition du tableau.
