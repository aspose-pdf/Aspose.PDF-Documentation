---
title: Remplacer le texte dans PDF par du code C++
linktitle: Remplacer le texte
type: docs
weight: 40
url: /fr/cpp/replace-text-in-pdf/
description: Remplacer le texte et les polices de PDF, ajuster la mise en page de remplacement et supprimer le texte des documents, pages ou régions à l’aide de C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Rechercher, remplacer, redimensionner et supprimer le texte PDF en C++
Abstract: Modifier le contenu existant de PDF à l’aide de TextFragmentAbsorber et de TextReplaceOptions. Les exemples couvrent le remplacement au niveau du document et局部, les modifications de police, l’ajustement de la remplacement et la suppression de texte visible ou invisible.
---

Utilisez TextFragmentAbsorber pour localiser le texte PDF existant et mettre à jour les fragments correspondants. Configurez les options de remplacement lorsque le nouveau texte doit s’adapter à un rectangle différent. Ces exemples opèrent sur le contenu textuel, et non sur le texte intégré dans des images numérisées.

## Avant de commencer

Configurez un projet C++ avec Aspose.PDF for C++ et appliquez votre licence si disponible. Les extraits sont des fonctions indépendantes adaptées des exemples fournis : les qualificatifs de fichier d’exemple et d’espace de noms ont été supprimés, tandis que les opérations PDF sont conservées. Incluez les en-têtes indiqués pour chaque fonction et appelez-les depuis votre application. Les fonctions utilitaires, le cas échéant, sont incluses dans le même bloc.

Passer le chemin PDF existant en tant que `inputFile`. Les exemples qui accèdent à la page 2 nécessitent au moins deux pages. Passer le chemin PDF de destination en tant que `outputFile`.

Les API principales utilisées ici sont [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextReplaceOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/), [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).

## Remplacer le texte

### Remplacer le texte sur toutes les pages

Rechercher sur chaque page la phrase exacte PDF et remplacer chaque occurrence par pdf, puis enregistrer le document modifié.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créez un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) pour la phrase littérale `PDF`.
1. Visitez toutes les pages et définissez le texte de chaque correspondance sur `pdf`.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnAllPages(String inputFile, String outputFile)
{
    String searchPhrase = String(u"PDF");
    String replacePhrase = String(u"pdf");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        document->get_Pages()->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### Remplacer le texte dans une région de page

Sur la page 1 uniquement, limiter la recherche du document au rectangle (300, 442, 500, 742) et remplacer les correspondances par DOC.

1. Ouvrez le PDF en entrée comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créer un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) pour `doc`.
1. Utilisez [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) pour limiter la recherche aux valeurs (300, 442, 500, 742) de la page 1.
1. Définissez le texte de chaque fragment correspondant sur `DOC`.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextInParticularPageRegion(String inputFile, String outputFile)
{
    String searchPhrase = String(u"doc");
    String replacePhrase = String(u"DOC");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        absorber->get_TextSearchOptions()->set_LimitToPageBounds(true);
        absorber->get_TextSearchOptions()->set_Rectangle(
            MakeObject<Aspose::Pdf::Rectangle>(300, 442, 500, 742, true));
        document->get_Pages()->idx_get(1)->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### Ajuster la largeur de remplacement sans définir la taille de la police

Prendre le premier fragment de la page 1, déplacer le bord gauche du rectangle vers l’intérieur de 50 points et le bord droit vers l’intérieur de 50 points, puis dupliquer son texte. L’exemple utilise AdjustSpaceWidth et ne modifie pas explicitement la taille de la police.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et utilisez [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) pour obtenir le premier fragment de texte de la page 1.
1. Déplacez les deux arêtes horizontales de son rectangle vers l’intérieur de 50 points.
1. Définissez le rectangle et [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) dans les options de remplacement, puis remplacez le texte du fragment par deux copies de lui-même.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftWithoutChangingFontSize(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto rectangle = fragment->get_Rectangle();
    rectangle->set_LLX(rectangle->get_LLX() + 50);
    rectangle->set_URX(rectangle->get_URX() - 50);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Utiliser un rectangle de remplacement basé sur une page

Prenez le premier fragment de la page 1 et définissez un rectangle de remplacement dérivé de la MediaBox de la page, avec des marges internes de 20 points à gauche, à droite et en haut. Dupliquez le texte du fragment et utilisez AdjustSpaceWidth.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionnez le premier fragment de texte de la page 1.
1. Construisez un rectangle à partir de la page [MediaBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) avec des marges de 20 points à gauche, à droite et en haut.
1. Définissez le rectangle et [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) dans les options de remplacement, puis doublez le texte du fragment.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto mediaBox = document->get_Pages()->idx_get(1)->get_MediaBox();
    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(
        mediaBox->get_LLX() + 20, mediaBox->get_LLY(),
        mediaBox->get_URX() - 20, mediaBox->get_URY() - 20);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Mettre à l’échelle le texte de remplacement pour remplir un rectangle

Prendre le premier fragment de la page 1, définir le rectangle de remplacement à (100, 300, 512, 692), et dupliquer le texte. Utiliser ScaleToFill conjointement avec AdjustSpaceWidth.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionnez le premier fragment de texte de la page 1.
1. Définissez les limites de remplacement sur (100, 300, 512, 692) et sélectionnez [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) et `ScaleToFill`.
1. Remplacez le texte du fragment par deux copies de lui-même.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Réduire le texte de remplacement pour qu’il tienne

Prendre le premier fragment de la page 1 et conserver son rectangle d’origine comme limite de remplacement. Dupliquer son texte et combiner ShrinkToFit avec AdjustSpaceWidth. Chaque exemple de premier fragment lève une exception si la page ne comporte aucun fragment de texte.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionner le premier fragment de texte de la page 1.
1. Utilisez le rectangle original du fragment comme limites de remplacement et sélectionnez [ShrinkToFit](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) et `AdjustSpaceWidth`.
1. Remplacez le texte du fragment par deux copies de lui-même.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Remplacer un espace réservé et définir son style

Rechercher tous les pages pour le substituant littéral [Long_placeholder_Long_placeholder] et le remplacer par John Smith, South Development Studio. Définir la police Calibri, taille 12 points et couleur bleu marine. L’implémentation fournie ne configure pas explicitement le reformattage des paragraphes ni l’ajustement des remplacements.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et recherchez, sur toutes les pages, le placeholder littéral `[Long_placeholder_Long_placeholder]`.
1. Remplacez chaque correspondance par John Smith, South Development Studio.
1. Définissez le texte de remplacement à Calibri 12 points en bleu marine.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AutomaticallyRearrangePageContents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"[Long_placeholder_Long_placeholder]"));
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->set_Text(String(u"John Smith, South Development Studio"));
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Calibri")));
        textFragment->get_TextState()->set_FontSize(12);
        textFragment->get_TextState()->set_ForegroundColor(Color::get_Navy());
    }

    document->Save(outputFile);
}
```

### Remplacer les correspondances d'une expression régulière

Sur la page 1, recherchez les valeurs correspondant à quatre chiffres, un trait d’union et quatre chiffres. Remplacez-les par ABC1-2XZY et appliquez la police Verdana, un texte en bleu et un fond vert clair.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et activez la recherche à l’aide d’expressions régulières pour quatre chiffres, un trait d’union, et encore quatre chiffres.
1. Visitez la page 1 et remplacez chaque correspondance par `ABC1-2XZY`.
1. Appliquez Verdana, un premier plan bleu et un fond vert clair à chaque remplacement.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextBasedOnRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d{4}-\\d{4}")));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    document->get_Pages()->idx_get(1)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->set_Text(String(u"ABC1-2XZY"));
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        fragment->get_TextState()->set_FontSize(12);
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_BackgroundColor(Color::get_LightGreen());
    }

    document->Save(outputFile);
}
```

## Remplacer les polices et supprimer les polices inutilisées

### Remplacer une police spécifique

Rechercher toutes les pages et modifier uniquement les fragments dont le nom de police est Arial-BoldMT en Verdana.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et collectez les fragments de texte de toutes les pages.
1. Vérifiez le nom de la police de chaque fragment et attribuez Verdana aux fragments utilisant `Arial-BoldMT`.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        if (String(u"Arial-BoldMT") == fragment->get_TextState()->get_Font()->get_FontName())
        {
            fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        }
    }

    document->Save(outputFile);
}
```

### Remplacer les polices et supprimer les ressources inutilisées

Créer des TextEditOptions avec RemoveUnusedFonts, visiter toutes les pages et modifier la police de chaque fragment trouvé en Times New Roman. Cet exemple remplace également les polices ; il ne s’agit pas uniquement d’une opération de nettoyage des ressources.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créez un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) avec [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) défini pour supprimer les polices inutilisées.
1. Visitez chaque page et définissez la police de chaque fragment collecté en Times New Roman.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextEditOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveUnusedFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<TextEditOptions>(TextEditOptions::FontReplace::RemoveUnusedFonts);
    auto absorber = MakeObject<TextFragmentAbsorber>(options);
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    }

    document->Save(outputFile);
}
```

## Supprimer le texte

### Supprimer le texte du document

Appelez RemoveAllText avec le document pour supprimer le contenu textuel sur toutes les pages, puis sauvegardez le résultat.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Passez le document à [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/) pour supprimer le texte de toutes les pages.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document);
    document->Save(outputFile);
}
```

### Supprimer le texte d’une page

Appelez RemoveAllText pour la page 1 uniquement. Les autres pages ne sont pas transmises à la méthode de suppression.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et récupérez la page 1.
1. Passez cette page à [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```

### Supprimer du texte d’une région de page

Supprimer le texte du rectangle (10, 200, 120, 600) sur la page 1. L’exemple ne supprime pas l’ensemble du contenu de la page ni ne traite les autres pages.

1. Ouvrez le fichier PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et extrayez la page 1.
1. Passez la page 1 et le rectangle (10, 200, 120, 600) à [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1),
                            MakeObject<Aspose::Pdf::Rectangle>(10, 200, 120, 600, true));
    document->Save(outputFile);
}
```

### Supprimer les fragments de texte invisibles

Visitez toutes les pages avec le jeu d’ajustement de remplacement défini sur None. Définissez un texte de fragment sur String::Empty uniquement lorsque son drapeau TextState::Invisible est true. Cela ne cible pas toutes les formes possibles de contenu masqué.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et configurez un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) avec un ajustement de remplacement défini sur `None`.
1. Visitez chaque page et examinez le drapeau [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) de chaque fragment.
1. Définissez le texte des fragments marqués invisibles sur `String::Empty`.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveHiddenText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextFragmentAbsorber>();
    textAbsorber->set_TextReplaceOptions(
        MakeObject<TextReplaceOptions>(TextReplaceOptions::ReplaceAdjustment::None));
    document->get_Pages()->Accept(textAbsorber);

    for (auto &fragment : textAbsorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_Invisible())
        {
            fragment->set_Text(String::Empty);
        }
    }

    document->Save(outputFile);
}
```

## Sujets de texte liés

- [Travail avec du texte](/pdf/fr/cpp/working-with-text/)
- [Ajouter du texte à PDF en C++](/pdf/fr/cpp/add-text-to-pdf-file/)
- [Ajouter des infobulles au texte PDF en C++](/pdf/fr/cpp/pdf-tooltip/)
- [Utiliser FloatingBox pour la mise en page PDF en C++](/pdf/fr/cpp/floating-box/)
- [Rotation du texte PDF en C++](/pdf/fr/cpp/rotate-text-inside-pdf/)
- [Recherche et extraction de texte PDF en C++](/pdf/fr/cpp/search-and-get-text-from-pdf/)
- [Format PDF Texte en C++](/pdf/fr/cpp/text-formatting-inside-pdf/)

Pour d'autres types et membres, voir [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
