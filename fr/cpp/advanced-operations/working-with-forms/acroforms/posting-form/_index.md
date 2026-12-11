---
title: Ajouter des actions de soumission de formulaire PDF en C++
linktitle: Publication de formulaires
type: docs
weight: 60
url: /fr/cpp/posting-form/
description: Ajouter un bouton de soumission ou configurer une SubmitFormAction explicite dans un PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Configurer les boutons de soumission et les cibles de soumission PDF en C++
Abstract: Découvrez comment ajouter des contrôles de soumission de formulaire à l’aide d’Aspose.PDF for C++++. Un exemple utilise FormEditor, tandis qu’un autre attache une SubmitFormAction à un champ bouton.
---

Ajouter un bouton de soumission ou configurer une SubmitFormAction explicite dans un PDF à l’aide d’Aspose.PDF for C++++.

## Ajouter un bouton de soumission avec FormEditor

L’URL localhost est une cible d’envoi d’exemple. La création du PDF n’envoie pas le formulaire ; l’envoi dépend de l’activation dans un visualiseur PDF compatible et d’un point de terminaison disponible.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) avec les chemins d’entrée et de sortie.
1. Appelez [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) avec le nom du bouton, la page 1, la légende, l’URL cible et le rectangle.
1. Enregistrez le PDF modifié.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## Joindre une action de soumission à un bouton

L'exemple conserve http://localhost:3000/submit en tant que point de terminaison local d'échantillon. Adaptez-le à l'application réceptrice ; l'extrait ne démarre pas de serveur ni n'effectue de soumission.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) et définissez son URL via [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Définissez les indicateurs ExportFormat et SubmitCoordinates.
1. Créez un [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) sur la page 1, définissez son nom et son libellé, puis attribuez-lui OnActivated.
1. Ajoutez le bouton à [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) sur la page 1.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
