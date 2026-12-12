---
title: Rotation des pages PDF en C++
linktitle: Rotation des pages
type: docs
weight: 90
url: /fr/cpp/rotate-pages/
description: Définir la rotation de chaque page PDF à 90 degrés à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Définir la rotation de chaque page PDF à 90 degrés en C++
Abstract: Découvrez comment parcourir un document PDF et définir la rotation de chaque page à l’aide d’Aspose.PDF for C++++. L’exemple attribue une rotation de 90 degrés à chaque page et enregistre le résultat.
---

Définir la rotation de chaque page PDF à 90 degrés à l’aide d’Aspose.PDF for C++++.

## Définir une rotation de 90 degrés pour toutes les pages

L’exemple définit une valeur absolue de rotation de 90 degrés, plutôt qu’une addition de 90 degrés à la rotation existante.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Définissez la rotation sur on90 à partir de [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
