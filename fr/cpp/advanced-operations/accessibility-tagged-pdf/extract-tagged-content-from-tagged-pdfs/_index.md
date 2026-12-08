---
title: Inspecter le contenu balisé PDF en C++
linktitle: Extraire le contenu balisé
type: docs
weight: 20
url: /fr/cpp/extract-tagged-content-from-tagged-pdfs/
description: Accéder au contenu balisé PDF en C++, inspecter les racines de la structure et les éléments enfants, et mettre à jour les métadonnées d’accessibilité.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspecter les racines de la structure PDF et mettre à jour le contenu balisé en C++
Abstract: Découvrez comment accéder au conteneur de contenu balisé et aux racines de la structure logique avec Aspose.PDF for C++. Inspecter les éléments enfants et mettre à jour leur contenu ainsi que leurs métadonnées d’accessibilité.
---

Accéder au conteneur de contenu balisé et inspecter la structure logique des documents PDF avec Aspose.PDF for C++. Les exemples illustrent l’initialisation des métadonnées, l’accès aux racines de la structure ainsi que l’inspection et la modification des éléments enfants.

## Obtenir le conteneur de contenu balisé

Accéder au contenu balisé et définir les métadonnées du document.

Cet exemple crée un nouveau document ; il n’extraie pas de texte à partir d’un PDF existant.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et obtenir son [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) à l’aide de [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Définissez le titre et la langue du document à l’aide de [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) et [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Enregistrez le document à l’aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetTaggedContent(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Simple Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");
    document->Save(outputFile);
}
```

## Accéder aux racines de la structure

Récupérer la racine de l’arborescence de la structure et l’élément racine du document.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et obtenir son [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) avec [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Définissez le titre et la langue du document avec [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) et [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Obtenez la racine de l’arborescence de la structure avec [get_StructTreeRootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Obtenez la racine du document avec [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Imprimez les représentations sous forme de chaînes des deux racines.
1. Enregistrez le document avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetRootStructure(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    std::cout << "StructTreeRootElement: " << taggedContent->get_StructTreeRootElement()->ToString() << std::endl;
    std::cout << "RootElement: " << taggedContent->get_RootElement()->ToString() << std::endl;

    document->Save(outputFile);
}
```

## Inspectez et mettez à jour les éléments enfants.

Lisez les propriétés d’accessibilité à partir d’un arbre de structure existant et mettez à jour les éléments imbriqués.

L’exemple suppose que la racine contient un enfant à l’index 1. Inspectez la structure d’entrée avant d’appliquer le même indexage à un autre document.

1. Ouvrez le fichier PDF balisé en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et récupérez son [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Lisez les enfants de la racine de l'arborescence avec [get_ChildElements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/).
1. Convertir chaque enfant applicable en [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/) et afficher son titre, sa langue, son texte réel, son texte d'extension et son texte alternatif.
1. Sélectionnez l’enfant racine à l’index 1 et parcourir ses enfants.
1. Mettre à jour les métadonnées de chaque enfant applicable.
1. Enregistrez le document avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AccessChildElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto taggedContent = document->get_TaggedContent();

    auto elementList = taggedContent->get_StructTreeRootElement()->get_ChildElements();
    for (const auto& element : elementList) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            std::cout << "StructureElement properties - "
            << "title: " << structureElement->get_Title()
            << ", language: " << structureElement->get_Language()
            << ", actual_text: " << structureElement->get_ActualText()
            << ", expansion_text: " << structureElement->get_ExpansionText()
            << ", alternative_text: " << structureElement->get_AlternativeText() << std::endl;
        }
    }

    auto firstChild = taggedContent->get_RootElement()->get_ChildElements()->idx_get(1);
    for (const auto& element : firstChild->get_ChildElements()) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            structureElement->set_Title(u"title");
            structureElement->set_Language(u"fr-FR");
            structureElement->set_ActualText(u"actual text");
            structureElement->set_ExpansionText(u"exp");
            structureElement->set_AlternativeText(u"alt");
        }
    }

    document->Save(outputFile);
}
```
