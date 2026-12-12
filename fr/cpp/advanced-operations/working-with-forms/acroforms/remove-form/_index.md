---
title: Supprimer les objets de forme X dans PDF en C++
linktitle: Supprimer les objets X de formulaire
type: docs
weight: 70
url: /fr/cpp/remove-form/
description: Supprimer tous les objets X de formulaire ou les ressources de机器 à écrire sélectionnées de la première page du PDF à l'aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les ressources XObject de formulaire de page avec C++
Abstract: Découvrez comment effacer ou supprimer sélectivement les ressources XObject de formulaire de page avec Aspose.PDF for C++. Ces exemples agissent sur la première collection de ressources de page plutôt que de supprimer les champs interactifs AcroForm.
---

## Effacer les XObject de formulaire de la première page

Cela supprime toutes les ressources Form XObject sur la page 1, y compris celles qui ne représentent pas des champs de formulaire interactif.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Récupérez [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) à partir des ressources de la page 1.
1. Appelez Clear() sur la collection.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>


using namespace System;
using namespace Aspose::Pdf;

void RemoveAllForms(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    forms->Clear();
    document->Save(outputFile);
}
```

## Supprimer les XObjects Typewriter correspondants

La collecte des noms avant la suppression évite de modifier la collection pendant qu’elle est énumérée. Pour supprimer un champ AcroForm par son nom, consultez le guide de modification AcroForm.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Énumérez les ressources [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) à la page 1.
1. Collectez les noms des ressources lorsque IT est Typewriter et que le sous-type est Form.
1. Supprimez les noms collectés à partir de [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/).
1. Enregistrez le PDF à l’aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void RemoveSpecifiedForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    std::vector<String> formNames;
    for (auto& form : forms)
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            formNames.push_back(forms->GetFormName(form));
        }
    }
    for (auto& formName : formNames)
    {
        forms->Delete(formName);
    }
    document->Save(outputFile);
}
```
