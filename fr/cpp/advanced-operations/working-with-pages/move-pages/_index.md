---
title: Déplacer les pages PDF en C++
linktitle: Déplacer des pages
type: docs
weight: 80
url: /fr/cpp/move-pages/
description: Déplacer des pages vers un nouveau PDF ou déplacer une page vers la fin de son document d’origine à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transférer des pages PDF et réordonner un document en C++
Abstract: Découvrez comment déplacer une ou plusieurs pages vers un nouveau PDF à l’aide d’Aspose.PDF for C++++. Un autre exemple déplace la deuxième page vers la fin de son document d’origine.
---

Déplacer des pages vers un nouveau PDF ou déplacer une page vers la fin de son document d’origine à l’aide d’Aspose.PDF for C++++.

## Déplacer une page vers un nouveau document

Fournir des chemins distincts pour sourceOutputFile et outputFile. L'entrée doit contenir la page 2.

1. Ouvrez l'PDF d'entrée et créer un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destination.
1. Appelez [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) pour copier la page 2 dans la destination.
1. Appelez [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) pour supprimer la page 2 de la source.
1. Enregistrez la source modifiée et la destination dans des chemins séparés à l'aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## Déplacer plusieurs pages vers un nouveau document

Utiliser un PDF comportant au moins deux pages et des chemins de sortie distincts.

1. Ouvrez le PDF d'entrée et créer une destination [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Copiez les pages 1 et 2 dans la destination à l'aide de [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Enregistrez la destination avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Passez le tableau de pages sélectionné à [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) sur la source.
1. Enregistrez la source modifiée dans sourceOutputFile avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## Déplacer la page 2 à la fin

Cet exemple déplace la page 2 à la fin ; il n’accepte pas une position de destination arbitraire.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajouter une copie de la page 2 à l’aide de [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Supprimez la page 2 originale à l’aide de [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
