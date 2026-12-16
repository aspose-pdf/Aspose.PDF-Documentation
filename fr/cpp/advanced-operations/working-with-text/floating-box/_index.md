---
title: Utiliser FloatingBox pour la mise en page PDF en C++
linktitle: Utilisation de FloatingBox
type: docs
weight: 30
url: /fr/cpp/floating-box/
description: Créer des conteneurs FloatingBox avec des bordures, des colonnes, des couleurs d’arrière-plan, des décalages et une alignement dans des documents PDF à l’aide de C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Construire des conteneurs de texte flottant et des mises en page en colonnes en C++
Abstract: Placer du texte dans des conteneurs FloatingBox avec Aspose.PDF for C++. Configurer les bordures, les largeurs et l’espacement des colonnes, les couleurs d’arrière-plan, le positionnement absolu, ainsi que l’alignement horizontal et vertical.
---

Un FloatingBox regroupe des paragraphes à l’intérieur d’un conteneur configurable. Utilisez-le pour des blocs de texte avec bordure, des dispositions en colonnes, des arrière-plans et du contenu de page positionné. Chaque exemple ci-dessous crée un nouveau document PDF.

## Avant de commencer

Configurez un projet C++ avec Aspose.PDF for C++ et appliquez votre licence, si disponible. Les extraits sont des fonctions indépendantes adaptées des exemples fournis : la déclaration d’en-tête du projet d’exemple et la qualification d’espace de noms ont été supprimées, tandis que les opérations PDF ont été conservées. Incluez les en-têtes indiqués avec chaque fonction et appelez-la depuis votre application. Les fonctions d’aide, le cas échéant, sont incluses dans le même bloc.

Passez le chemin de destination PDF en tant que `outputFile`. La plupart des fonctions créent leur propre texte et n’utilisent pas `inputFile` ; les exceptions concernant la lecture de texte, d’images ou de polices sont décrites ci-dessous. Assurez-vous que les polices nommées dans chaque exemple sont disponibles.

Les principales API utilisées ici sont [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).}

## Utilisation de base de FloatingBox

### Créer un conteneur de texte avec bordure

Créer une FloatingBox de 400 par 30 points, dotée d’une bordure verte foncée, désactiver la répétition, et ajouter un fragment de texte avant d’ajouter la boîte aux paragraphes de la page.

1. Créez une page et un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de 400 par 30 points avec une bordure verte foncée.
1. Désactiver la répétition de la boîte, ajouter un fragment de texte à la boîte, puis ajouter la boîte aux paragraphes de la page.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Prise en charge des colonnes multiples

### Faire défiler le texte en trois colonnes

Calculez les largeurs des colonnes à partir de la largeur de la page, des marges et des espaces de 10 points. Configurez trois colonnes sur une FloatingBox répétitive et ajoutez dix copies du paragraphe fourni.

1. Créez une page et calculer les largeurs des colonnes à partir de la largeur de la page, des marges et d’écartements de 10 points.
1. Configurez un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) répétitif comportant trois colonnes, ainsi que les largeurs et l’espacement calculés.
1. Ajoutez dix copies du paragraphe à la boîte et ajoutez la boîte à la page.
1. Enregistrez le PDF sous `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Commencez chaque paragraphe dans une colonne

Utilisez la même disposition à trois colonnes et définissez IsFirstParagraphInColumn sur chaque fragment ajouté pour forcer le début d’une colonne.

1. Créez une page et configurez un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) répétitif comportant trois colonnes séparées par des espaces de 10 points.
1. Activez [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) sur chaque fragment avant de l’ajouter à la boîte.
1. Ajoutez la boîte aux paragraphes de la page.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Contexte et positionnement

### Définir une couleur de fond

Créer une boîte de 400 sur 30 points avec un fond vert clair et la répétition désactivée.

1. Créez une page et un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de 400 pixels de large sur 30 points de hauteur avec un fond vert clair.
1. Désactiver la répétition, ajouter du texte à la boîte et ajouter la boîte aux paragraphes de la page.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Placer une boîte avec des décalages

Définir Top à 45 et Left à 15, choisir le positionnement absolu, et ajouter la boîte bordée entre deux fragments de texte normal.

1. Créez un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) bordé et y ajouter un fragment de texte.
1. Définissez `Top` sur 45, `Left` sur 15 et le mode de positionnement sur `Absolute`.
1. Insérez la boîte entre deux fragments de texte dans les paragraphes de la page.
1. Enregistrez le PDF sous `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### Aligner les conteneurs flottants

Créez trois boîtes bordées de 100 par 100 points alignées à droite. Comparez l’alignement vertical inférieur, central et supérieur.

1. Créez un [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et trois boîtes de 100 x 100 points avec bordures et du texte.
1. Aligner les boîtes à droite et définir les alignements verticaux respectivement en bas, au centre et en haut.
1. Ajoutez les trois boîtes aux paragraphes de la page.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## Sujets de texte liés

- [Travaililler avec du texte](/pdf/fr/cpp/working-with-text/)
- [Ajouter du texte au PDF en C++](/pdf/fr/cpp/add-text-to-pdf-file/)
- [Ajouter des info-bulles au texte PDF en C++](/pdf/fr/cpp/pdf-tooltip/)
- [Remplacer le texte dans PDF par du C++](/pdf/fr/cpp/replace-text-in-pdf/)}
- [ Pivoter le texte PDF en C++](/pdf/fr/cpp/rotate-text-inside-pdf/)
- [Rechercher et extraire le texte PDF en C++](/pdf/fr/cpp/search-and-get-text-from-pdf/)
- [Format PDF Texte en C++](/pdf/fr/cpp/text-formatting-inside-pdf/)

Pour d’autres types et membres, voir [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
