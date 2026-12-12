---
title: Extraire les pages PDF en C++
linktitle: Extraire des pages
type: docs
weight: 60
url: /fr/cpp/extract-pages/
description: Copier les pages PDF sélectionnées vers un nouveau document tout en conservant le fichier d’entrée à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copier les pages PDF sélectionnées vers des documents distincts en C++
Abstract: Découvrez comment extraire une ou plusieurs pages PDF vers un nouveau document à l’aide d’Aspose.PDF for C++++. Les exemples copient les pages sélectionnées tout en conservant le fichier d’entrée.
---

Copier les pages PDF sélectionnées vers un nouveau document tout en conservant le fichier d’entrée à l’aide d’Aspose.PDF for C++++.

## Extraire une page unique

Le PDF d'entrée doit contenir la page 2. Le document source n'est pas modifié.

1. Ouvrez le PDF d'entrée et créer un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de sortie.
1. Appelez [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) pour copier la page 2 dans le document de sortie.
1. Enregistrez la sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## Extraire plusieurs pages

L'entrée PDF doit contenir au moins trois pages.

1. Ouvrez l'entrée PDF et créez une sortie [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un tableau contenant les numéros de page 2 et 3.
1. Appelez [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) pour chaque page sélectionnée dans l'ordre fourni.
1. Enregistrez la sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
