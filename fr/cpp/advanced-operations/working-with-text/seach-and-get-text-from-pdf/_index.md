---
title: Rechercher et extraire le texte PDF en C++
linktitle: Rechercher et obtenir du texte
type: docs
weight: 60
url: /fr/cpp/search-and-get-text-from-pdf/
description: Rechercher et extraire le texte PDF, inspecter les propriétés des fragments, utiliser des expressions régulières et ajouter des liens vers les correspondances en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraire le texte PDF et inspecter les résultats de recherche en C++
Abstract: Utiliser TextAbsorber pour les chaînes extraites et TextFragmentAbsorber pour les fragments de texte et leurs propriétés. Les exemples couvrent les filtres de page et de région, les expressions régulières, les modèles multiples, l’inspection de style, les hyperliens et la sortie d’image de page.
---

Utilisez TextAbsorber lorsque vous avez besoin d’une chaîne de texte et TextFragmentAbsorber lorsque vous avez besoin de correspondances individuelles, de positions ou de propriétés de police. Les exemples lisent le texte existant en PDF ; ils ne réalisent pas d’OCR sur des images numérisées. Les index de page dans ces exemples C++ commencent à 1.

## Avant de commencer

Configurez un projet C++ avec Aspose.PDF for C++ et appliquez votre licence le cas échéant. Les extraits de code sont des fonctions indépendantes issues des exemples fournis : la rubrique et la qualification d’espace de noms de l’exemple de projet ont été supprimées, tandis que les opérations PDF ont été conservées. Incluez les en-têtes indiqués pour chaque fonction et appelez-la à partir de votre application. Les fonctions auxiliaires, le cas échéant, sont incluses dans le même bloc.

Passez le chemin PDF existant en tant que `inputFile`. Les exemples qui accèdent à la page 2 nécessitent au moins deux pages. Les exemples réservés à la console n’utilisent pas `outputFile` ; l’exemple d’hyperlien écrit un PDF, et l’exemple de rendu de page écrit des fichiers PNG.

Les principales API utilisées ici sont [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/), [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Extraire le texte et inspecter les fragments

### Extraire le texte d'une région sur toutes les pages

Utilisez l'extraction de texte en texte brut et un rectangle de recherche de (0, 0, 842, 250), puis parcourez chaque page. Affichez la chaîne extraite résultante ; malgré l'intitulé de la console, il ne s'agit pas d'un décompte de fragments.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créez un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) en mode d’extraction [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Restreindre l’extraction au rectangle (0, 0, 842, 250) et visiter chaque page.
1. Affichez le texte extrait.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Extraire le texte d’une région sur la page 2

Utilisez les mêmes paramètres d’extraction et le même rectangle, mais ne visitez que la page 2. Le document d’entrée doit contenir au moins deux pages.

1. Ouvrez un PDF contenant au moins deux pages en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créez un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) en mode [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Restreindre l’extraction au rectangle (0, 0, 842, 250) et visiter la page 2.
1. Affichez le texte extrait.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Inspector les propriétés du fragment de texte

Visitez toutes les pages et imprimez chaque fragment de texte, sa position, les indentations X et Y, le nom de la police, l’accessibilité et les indicateurs d’intégration de la police, son statut de sous-ensemble, sa taille, ainsi que sa couleur de premier plan.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et visitez toutes les pages avec un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Lisez le texte, la position, le nom et les indicateurs de la police, la taille de police, et la couleur de premier plan de chaque fragment.
1. Affichez les propriétés collectées.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### Trouvez une phrase sur la page 2

Rechercher la page 2 pour « whale » et afficher le texte et la position de chaque résultat.

1. Ouvrez un PDF contenant au moins deux pages en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créer un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) pour `whale`.
1. Visitez la page 2 et imprimez le texte et la position de chaque correspondance.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Réutiliser un absorbeur entre les visites

Rechercher la page 1 pour « whale » et imprimer les résultats accumulés. Ensuite, visiter la page 2 et l’ensemble du document avec le même absorbant avant d’imprimer à nouveau. Des visites répétées peuvent accumuler des correspondances répétées ; il ne s’agit pas d’un rapport page par page dédoublonné.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et définissez la phrase d’absorbeur sur `whale`.
1. Visitez la page 1 et imprimez ses correspondances.
1. Réutilisez le même absorbeur pour visiter la page 2, puis l’ensemble du document.
1. Affichez les correspondances accumulées, y compris les doublons éventuels.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## Phrases et modèles de recherche

### Trouver une phrase dans une région de page

Rechercher « elephant » dans (0, 0, 842, 250) sur la page 2 et afficher chaque correspondance ainsi que sa position.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et configurer un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) pour `elephant` dans (0, 0, 842, 250).
1. Visitez la page 2 et imprimez chaque correspondance ainsi que sa position.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Rechercher avec une expression régulière

Rechercher la page 2 pour les nombres décimaux à l’aide du modèle \d++\.\d++ avec la recherche par expression régulière activée.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et configurer un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) avec le modèle de nombre décimal `\d+\.\d+` et la recherche par expression régulière.
1. Visitez la page 2 et imprimez chaque correspondance ainsi que sa position.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Rechercher plusieurs modèles

Recherchez chaque page à l’aide d’expressions régulières distinctes pour le whale et l’éléphant. Lisez chaque collection de résultats de motifs à partir de RegexResults et affichez le texte du fragment ainsi que sa position.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et créez un absorbeur doté d’expressions régulières distinctes pour `whale` et `elephant`.
1. Visitez toutes les pages et récupérez les correspondances de chaque modèle à partir de [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Affichez le texte et la position de chaque correspondance.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## Utilisation et inspection des résultats de recherche

### Transformer les mots correspondants en hyperliens

Sur la page 1, recherchez « whale » ou « elephant », mettez chaque occurrence en bleu avec un soulignement, et attribuez un WebHyperlink Wikipedia basé sur le mot correspondant. Enregistrez le PDF modifié.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et rechercher la page 1 pour `whale` ou `elephant` à l’aide d’une expression régulière.
1. Stylez chaque fragment correspondant en bleu avec un soulignement.
1. Assigner un [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) à l’article Wikipédia correspondant au mot trouvé.
1. Enregistrez le PDF dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### Inspecter les fragments gras et invisibles

Visitez la page 1 et imprimez les fragments dont la propriété FontStyle est égale à Bold, ainsi que les fragments pour lesquels la propriété Invisible est activée. La vérification d’égalité porte sur la valeur exacte Bold, et non sur toutes les combinaisons contenant l’indicateur bold.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et collectez les fragments de texte de la page 1.
1. Affichez le texte des fragments dont le style de police est égal à `Bold`.
1. Vérifiez la balise [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) de façon indépendante et affichez le texte des fragments marqués comme invisibles.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### Rendre les pages et signaler les coordonnées du texte

Rechercher les séquences non blanches sur chaque page, convertir chaque page en PNG à 150 DPI, et afficher les coordonnées Y supérieures du fragment et de la page. Fournir un nom de fichier de sortie se terminant par .png afin que le numéro de page puisse être inséré dans chaque nom de fichier de sortie. L’implémentation fournie ne dessine pas d’annotations de surbrillance et n’enregistre pas de PDF mis en surbrillance.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et configurer un absorbant d’expressions régulières pour faire correspondre des séries de caractères non vides.
1. Visitez chaque page et gérez-la sous forme d’un PNG numéroté à 150 DPI avec [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/).
1. Affichez la coordonnée Y supérieure de chaque fragment trouvé à côté de la coordonnée Y supérieure de la page.

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## Sujets de texte associés

- [Travailler avec du texte](/pdf/fr/cpp/working-with-text/)
- [Ajouter du texte à PDF en C++](/pdf/fr/cpp/add-text-to-pdf-file/)
- [Ajouter des info-bulles au texte PDF en C++](/pdf/fr/cpp/pdf-tooltip/)
- [Utiliser FloatingBox pour la mise en page PDF en C++](/pdf/fr/cpp/floating-box/)
- [Remplacer du texte dans PDF avec du C++](/pdf/fr/cpp/replace-text-in-pdf/)}
- [Rotation du texte en PDF en C++](/pdf/fr/cpp/rotate-text-inside-pdf/)
- [Format PDF Texte en C++](/pdf/fr/cpp/text-formatting-inside-pdf/)

Pour d'autres types et membres, voir [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
