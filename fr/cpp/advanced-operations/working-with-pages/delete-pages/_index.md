---
title: Supprimer des pages PDF en C++
linktitle: Supprimer des pages
type: docs
weight: 50
url: /fr/cpp/delete-pages/
description: Supprimer une page ou un ensemble sélectionné de pages à partir d’un document PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer une seule page ou plusieurs pages à partir de fichiers PDF en C++
Abstract: Découvrez comment supprimer une page PDF unique ou un ensemble sélectionné de pages à l’aide d’Aspose.PDF for C++++. Enregistrez le document modifié après avoir supprimé les pages spécifiées.
---

Supprimer une page ou un ensemble sélectionné de pages à partir d’un document PDF à l’aide d’Aspose.PDF for C++++.

## Supprimer une seule page

Le PDF d'entrée doit contenir la page 2.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) sur [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) pour la page 2.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## Supprimer plusieurs pages

Le fichier PDF d'entrée doit contenir au moins quatre pages.

1. Ouvrez le fichier PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un tableau contenant les numéros de page 2, 3 et 4.
1. Passez le tableau à [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) sur [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
