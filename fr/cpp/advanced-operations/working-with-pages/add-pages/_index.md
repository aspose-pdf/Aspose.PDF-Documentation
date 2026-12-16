---
title: Ajouter des pages PDF en C++
linktitle: Ajouter des pages
type: docs
weight: 10
url: /fr/cpp/add-pages/
description: Ajouter des pages vierges, insérer une page à une position spécifique ou copier une page à partir d’un autre PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter, insérer et copier des pages dans des fichiers PDF en C++
Abstract: Découvrez comment ajouter une page vide PDF ou l’insérer à une position spécifiée à l’aide d’Aspose.PDF for C++++. Un exemple distinct permet de copier une page à partir d’un autre document PDF.
---

Ajouter des pages vides, insérer une page à une position précise ou copier une page à partir d’un autre PDF à l’aide d’Aspose.PDF for C++++.

## Ajouter une page vide à la fin

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) sur le document [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## Insérer une page vide

Utiliser un PDF d'entrée comportant au moins une page.

1. Ouvrez le PDF d’entrée comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) sur [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) à la position 2.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## Copier une page à partir d’un autre document

La sortie contient une nouvelle page textuelle suivie de la page copiée.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) de sortie et ouvrir le PDF d’entrée.
1. Ajoutez une première page avec une [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Appelez [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) pour ajouter la page 1 à partir de l’PDF d’entrée.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
