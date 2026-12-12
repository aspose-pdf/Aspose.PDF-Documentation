---
title: Rotater le texte PDF en C++
linktitle: Rotater le texte
type: docs
weight: 50
url: /fr/cpp/rotate-text-inside-pdf/
description: Faire pivoter des fragments de texte PDF individuels et des paragraphes entiers à l’aide de TextBuilder et des paragraphes de page en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Contrôler la rotation des fragments de texte PDF et des paragraphes en C++
Abstract: Créer un texte PDF tourné à l’aide de TextFragmentState et TextParagraph. Comparer les fragments positionnés, les lignes de paragraphe individuellement tournées, l’écoulement des paragraphes sur la page et la rotation des paragraphes complets multilignes.
---

Appliquer une rotation à un fragment via son TextState ou faire pivoter un TextParagraph entier. Ces exemples génèrent de nouveaux documents contenant du texte tourné ; ils ne font pas pivoter le texte existant dans un PDF d’entrée.

## Avant de commencer

Configurez un projet C++ avec Aspose.PDF for C++ et appliquez votre licence si elle est disponible. Les extraits sont des fonctions indépendantes issues des exemples fournis : la déclaration d’en-tête du projet d’exemple et la portée de l’espace de noms ont été supprimées, tandis que les opérations PDF ont été conservées. Incluez les en-têtes indiqués pour chaque fonction et appelez-les depuis votre application. Les fonctions d’assistance, le cas échéant, sont incluses dans le même bloc.

Passer le chemin de destination de l’PDF en tant que `outputFile`. La plupart des fonctions créent leur propre texte et n’utilisent pas `inputFile` ; les exceptions qui lisent du texte, des images ou des polices sont décrites ci-dessous. Vérifiez que les polices désignées par chaque exemple sont disponibles.

Les principales API utilisées ici sont [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).

## Faire pivoter des fragments de texte

### Faire pivoter des fragments positionnés avec TextBuilder

Créer trois fragments à des positions horizontales différentes. Laisser le premier non tourné et faire pivoter les deux suivants de 45 et 90 degrés, puis les ajouter chacun avec TextBuilder.

1. Créez une page et définir les positions et les polices de trois fragments textuels.
1. Garder le premier fragment non tourné et définir les rotations des autres fragments à 45 et 90 degrés.
1. Ajouter chaque fragment avec [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### Pivoter les lignes de paragraphes individuels

Ajouter trois fragments à un paragraphe en (200, 600). Faire pivoter le premier fragment de 45 degrés et le troisième de -45 degrés, tout en laissant le fragment du milieu non pivoté.

1. Créez une page et positionner une [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) en (200, 600).
1. Faites pivoter les premier et troisième fragments de 45 et -45 degrés, et laissez le fragment central non rotatif.
1. Ajoutez les trois fragments sous forme de lignes et ajoutez le paragraphe contenant [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### Pivoter les fragments dans le flux de texte de la page

Ajouter trois fragments directement aux paragraphes de la page. Laisser le premier non tourné et définir des rotations de 315 et 270 degrés sur les deux autres.

1. Créez un [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et styliser trois fragments de texte.
1. Garder le premier fragment non tourné et fixer les autres rotations à 315 et 270 degrés.
1. Ajoutez les fragments directement aux paragraphes de la page.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## Pivoter des paragraphes entiers

### Rotation de paragraphes multilignes

Utilisez la fonction d’aide incluse rotatedLine pour créer trois lignes stylisées par paragraphe. Tracez quatre paragraphes en (200, 600), rotatés de 45, 135, 225 et 315 degrés.

1. Créez une page et utiliser `rotatedLine()` pour construire des fragments de texte stylisés.
1. Créez quatre paragraphes en (200, 600) avec des rotations de 45, 135, 225 et 315 degrés.
1. Ajouter trois lignes à chaque paragraphe et ajouter les paragraphe avec [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## Sujets de texte associés

- [Travail avec le texte](/pdf/fr/cpp/working-with-text/)
- [Ajouter du texte à PDF en C++](/pdf/fr/cpp/add-text-to-pdf-file/)
- [Ajouter des infobulles au texte PDF en C++](/pdf/fr/cpp/pdf-tooltip/)
- [ Utiliser FloatingBox pour la mise en page PDF en C++ ](/pdf/fr/cpp/floating-box/)
- [ Remplacer du texte dans PDF avec C++ ](/pdf/fr/cpp/replace-text-in-pdf/)
- [Rechercher et extraire le texte PDF en C++](/pdf/fr/cpp/search-and-get-text-from-pdf/)
- [Formater le texte PDF en C++](/pdf/fr/cpp/text-formatting-inside-pdf/)

Pour d'autres types et membres, voir [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
