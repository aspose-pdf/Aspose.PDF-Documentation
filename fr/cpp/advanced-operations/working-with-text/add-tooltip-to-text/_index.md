---
title: Ajouter des infobulles au texte PDF en C++
linktitle: Infobulle PDF
type: docs
weight: 20
url: /fr/cpp/pdf-tooltip/
description: Ajouter des infobulles au texte PDF recherché et afficher un champ de texte masqué au survol à l’aide de champs de formulaire et d’actions en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des infobulles pour le texte PDF en C++
Abstract: Utiliser les résultats de la recherche textuelle pour positionner des champs de formulaire interactifs au-dessus du texte PDF. Les exemples définissent les infobulles des boutons et attachent des actions d’affichage et de masquage à un champ de texte en lecture seule.
---

Créer des infobulles pour le texte PDF à l’aide de champs de formulaire positionnés au-dessus du texte correspondant. Ces exemples génèrent un PDF d’une page, l’enregistrent et le rouvrent afin d’obtenir les limites du texte, puis ajoutent les champs interactifs. Le comportement des infobulles et de survol dépend du visualiseur PDF prenant en charge les champs de formulaire et les actions.

## Avant de commencer

Configurez un projet C++ avec Aspose.PDF for C++ et appliquez votre licence le cas échéant. Les extraits sont des fonctions indépendantes issues des exemples fournis : les qualificatifs de header et d’espace de noms de l’exemple de projet ont été supprimés, tandis que les opérations PDF ont été conservées. Incluez les headers indiqués pour chaque fonction et appelez-la depuis votre application. Les fonctions utilitaires, le cas échéant, sont incluses dans le même bloc.

Transmettez le chemin PDF de destination sous forme de `outputFile`. La plupart des fonctions créent leur propre texte et n’utilisent pas `inputFile` ; les exceptions qui lisent du texte, des images ou des polices de caractères sont décrites ci-dessous. Assurez-vous que les polices de caractères nommées dans chaque exemple soient disponibles.

Les principales API utilisées ici sont [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## Info-bulles pour le texte

### Ajouter des info-bulles au texte recherché

Rechercher le texte généré sur toutes les pages et créer des objets ButtonField au-dessus des rectangles correspondants. Définir AlternateName sur le texte court ou long de l’infobulle, puis ajouter les champs à la page 1, qui est la seule page créée par cet exemple.

1. Créez et enregistrer un PDF d’une seule page contenant les phrases à rechercher.
1. Rouvrir le PDF et utiliser [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) pour trouver les deux phrases dans l’ensemble du document.
1. Créez une [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) à chaque correspondance, définir son `AlternateName` sur le texte de l’infobulle, puis ajouter les champs à la page 1.
1. Enregistrez le PDF dans `outputFile` à l’aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### Afficher un bloc de texte masqué au survol de la souris

Recherchez la phrase générée et utilisez sa première occurrence comme rectangle déclencheur. Ajoutez un champ de texte masqué en lecture seule sur la page 1 aux coordonnées (100, 700, 220, 740), puis attachez des objets HideAction aux événements OnEnter et OnExit du bouton afin d’afficher et masquer ce champ.

1. Créez et enregistrez un PDF d’une seule page contenant la phrase déclencheur.
1. Rouvrez le PDF, recherchez la phrase à l’aide de [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), et utilisez la première occurrence comme rectangle déclencheur.
1. Ajoutez un [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) masqué et en lecture seule sur la page 1, puis placez un [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) au-dessus de la correspondance.
1. Attachez des objets [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) aux événements `OnEnter` et `OnExit` du bouton afin d’afficher et masquer la zone de texte.
1. Enregistrez le PDF sous `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## Sujets de texte connexes

- [Travail sur le texte](/pdf/fr/cpp/working-with-text/)
- [Ajouter du texte au PDF en C++](/pdf/fr/cpp/add-text-to-pdf-file/)
- [Utiliser FloatingBox pour la mise en page du PDF en C++](/pdf/fr/cpp/floating-box/)
- [Remplacer du texte dans le PDF en C++](/pdf/fr/cpp/replace-text-in-pdf/)
- [Pivoter le texte du PDF en C++](/pdf/fr/cpp/rotate-text-inside-pdf/)
- [Recherche et extraction du texte PDF en C++](/pdf/fr/cpp/search-and-get-text-from-pdf/)
- [Mise en forme du texte PDF en C++](/pdf/fr/cpp/text-formatting-inside-pdf/)

Pour d'autres types et membres, voir [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
