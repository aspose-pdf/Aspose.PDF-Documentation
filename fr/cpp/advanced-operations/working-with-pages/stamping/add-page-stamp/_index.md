---
title: Ajouter des tampons de page PDF en C++
linktitle: Tampons de page
type: docs
weight: 130
url: /fr/cpp/page-stamps-in-the-pdf-file/
description: Utiliser la première page d’un autre PDF comme tampon d’arrière-plan sur la première page d’un PDF cible avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Superposer une page PDF source en tant qu’arrière-plan en C++
Abstract: Découvrez comment utiliser PdfPageStamp pour superposer la première page d’un autre PDF sur la première page d’un document cible avec Aspose.PDF for C++. Le tampon utilise le mode arrière-plan et ajoute du contenu de page sans insérer une nouvelle page.
---

Utiliser la première page d’un autre PDF comme tampon d’arrière-plan sur la première page d’un PDF cible avec Aspose.PDF for C++.

## Tamponner une page provenant d’un autre PDF

Les deux PDF doivent contenir au moins une page. Cette opération superpose le contenu des pages plutôt qu’elle n’ajoute une page supplémentaire au document cible.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) à partir du fichier pageStampFile et du numéro de page source 1.
1. Activer le mode arrière-plan.
1. Appelez [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) sur la page cible 1.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
