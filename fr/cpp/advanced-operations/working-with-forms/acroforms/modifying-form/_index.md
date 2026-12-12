---
title: Modifier les champs de forme PDF en C++
linktitle: Modifier AcroForm
type: docs
weight: 50
url: /fr/cpp/modifying-form/
description: Lire et définir les limites des champs texte, modifier l’apparence des champs, supprimer un champ nommé et effacer le texte dans les objets X de forme sélectionnés à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mettre à jour les limites, les polices et le contenu des champs PDF en C++
Abstract: Découvrez comment modifier les paramètres des champs texte et supprimer un champ nommé AcroForm à l’aide d’Aspose.PDF for C++++. Un exemple distinct efface le texte à l’intérieur des objets X de forme « Typewriter » correspondants sur la première page.
---

Lire et définir les limites des champs texte, modifier l’apparence des champs, supprimer un champ nommé et effacer le texte dans les objets X de forme sélectionnés à l’aide d’Aspose.PDF for C++++.

## Lire la limite de texte du premier champ

Le formulaire doit contenir au moins un champ. Seul le premier champ est examiné ; outputFile n’est pas utilisé.

1. Ouvrez l’PDF d’entrée comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez l’index 0 dans le tableau Fields du formulaire.
1. Converter le champ en [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/).
1. Affichez MaxLen si la conversion réussit.

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void GetFieldLimit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        std::cout << (String::Format(u"Limit: {0}", textBoxField->get_MaxLen())) << std::endl;
    }
}
```

## Définir une limite de caractères pour un champ nommé

L'entrée doit contenir le champ cible. Ce fragment conserve l'appel qualifié Save() de la classe de base issue de la source.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) et lier l'entrée PDF.
1. Appelez [SetFieldLimit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour le prénom avec une limite de 15.
1. Enregistrez via l'implémentation de base SaveableFacade.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;

void SetFieldLimit(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::FormEditor>();
    form->BindPdf(inputFile);
    form->SetFieldLimit(String(u"First Name"), 15);
    form->Aspose::Pdf::Facades::SaveableFacade::Save(outputFile);
}
```

## Changer la police du premier champ de texte

Le formulaire doit comporter au moins un champ et Calibri doit être disponible.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez l'index 0 du champ de formulaire et le convertir en [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/).
1. Créez un [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/) à l'aide de Calibri avec une taille de 10 et du texte noir à partir de [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/),.
1. Affecter l'apparence une fois la conversion réussie.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void SetFormFieldFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        textBoxField->set_DefaultAppearance(MakeObject<DefaultAppearance>(
            FontRepository::FindFont(String(u"Calibri")), 10, Color::get_Black()->ToRgb()));
    }

    document->Save(outputFile);
}
```

## Supprimer un champ AcroForm nommé

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez Delete() sur [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) pour le champ nommé « Prénom ».
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void DeleteFormField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->Delete(String(u"First Name"));
    document->Save(outputFile);
}
```

## Effacer le texte dans les objets XObjects Typewriter correspondants

Cela modifie les objets XObjects de formulaire sélectionnés, et non les valeurs de tous les champs AcroForm.

1. Ouvrez l’PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Énumérer les ressources [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) sur la page 1.
1. Sélectionnez les ressources dont le type (IT) est Machine à écrire et le sous-type est Formulaire.
1. Visiter chaque ressource sélectionnée à l’aide de [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Définissez le texte de chaque fragment détecté comme une chaîne vide.
1. Enregistrez l’PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>

#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void ClearTextInForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& form : document->get_Pages()->idx_get(1)->get_Resources()->get_Forms())
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            absorber->Visit(form);

            for (auto& fragment : absorber->get_TextFragments())
            {
                fragment->set_Text(String::Empty);
            }
        }
    }
    document->Save(outputFile);
}
```
