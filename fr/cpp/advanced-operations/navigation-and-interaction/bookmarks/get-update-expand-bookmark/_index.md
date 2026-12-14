---
title: Obtenez, mettez à jour et développez les signets PDF en C++
linktitle: Obtenez, Mettez à jour et Développez un signet
type: docs
weight: 20
url: /fr/cpp/get-update-and-expand-bookmark/
description: Lisez les titres, les styles et les numéros de page des signets, mettez à jour un signet enfant et développez les contours de niveau supérieur en utilisant Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspecter les cibles d'Outline PDF et mettre à jour l'affichage des signets en C++
Abstract: Lire les propriétés des signets et les numéros de pages de destination avec Aspose.PDF for C++. Les exemples mettent également à jour le premier signet enfant et configurent le document pour afficher les rubriques de niveau supérieur développées.
---

Utilisez ces exemples pour inspecter les propriétés des rubriques ou modifier les signets existants. L'exemple de mise à jour nécessite une première entrée de niveau supérieur contenant au moins un enfant.

Configurez le Aspose.PDF for C++ et créez le répertoire de sortie avant d'exécuter les exemples qui enregistrent un fichier. Les extraits conservent les inclusions source, les paramètres de fonction, les coordonnées et les paramètres d'action, l'en-tête du lanceur de projet étant omis.

## Lire les signets de niveau supérieur

Imprimez le titre, l’indicateur italique, l’indicateur gras et la couleur de chaque signet de niveau supérieur.

1. Ouvrez le fichier d'entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez les index [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) à base 1.
1. Lisez et affichez le titre et les propriétés de style du [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## Lire les signets enfants

Afficher les propriétés des signets de niveau supérieur et les mêmes propriétés pour leurs enfants immédiats. L'exemple ne parcourt pas les niveaux plus profonds.

1. Ouvrez le fichier d'entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez le document [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. Lisez chaque [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) et imprimer son titre et son style.
1. Énumérer les enfants immédiats de l'élément et imprimer leurs propriétés.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## Lire les numéros de page des signets

Utiliser PdfBookmarkEditor pour extraire les signets et imprimer le titre, la page cible et l'action. L'indentation est construite à partir du Niveau de chaque signet.

1. Créez un [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) et liez l'entrée PDF.
1. Appelez [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/).
1. Lisez chaque niveau [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/), le titre, le numéro de page et l'action, puis imprimez‑les.
1. Fermez le [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## Mettre à jour un signet enfant

Sélectionnez le premier enfant du premier signet de niveau supérieur, renommez-le Updated Outline, et activez le texte en gras et en italique. L'entrée doit contenir cette hiérarchie.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) de l'arbre de plan du document.
1. Sélectionnez son premier enfant à l’aide de [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/).
1. Définissez le titre de l’enfant, ainsi que les indicateurs d’italic et de gras.
1. Enregistrez le résultat à l’aide de [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## Développer les signets de niveau supérieur

Définissez le mode de page du document sur UseOutlines et marquez chaque signet de niveau supérieur comme ouvert. L'exemple ne définit pas récursivement Open sur chaque descendant.

1. Ouvrez l'entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Définissez [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) sur UseOutlines.
1. Itérez sur le [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/). de niveau supérieur.
1. Définissez [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) sur true pour chaque élément.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
