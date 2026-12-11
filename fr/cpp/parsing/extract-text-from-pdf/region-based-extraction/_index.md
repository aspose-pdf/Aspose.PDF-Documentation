---
title: Extraction de texte par région en C++
linktitle: Extraction par région
type: docs
weight: 20
url: /fr/cpp/region-based-extraction/
description: Extraire le texte d’un rectangle de page et inspecter l’exemple de géométrie de paragraphe fourni à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraire le texte PDF contenu dans un rectangle de page en C++
Abstract: Découvrez comment limiter l’extraction de texte PDF à un rectangle sur une page sélectionnée à l’aide d’Aspose.PDF for C++++. Configurez TextSearchOptions et LimitToPageBounds, puis utilisez TextAbsorber pour écrire le texte de la région dans un fichier.
---

## Extraire le texte à partir d’un rectangle

Restreindre l'extraction à une région fournie sur la page sélectionnée.

Fournir un numéro de page valide et un rectangle dans le système de coordonnées de la page.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) et un [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) à l’aide du [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) fourni.
1. Activer LimitToPageBounds et définir les options de recherche.
1. Sélectionnez pageNumber, puis appelez Accept() avec l’absorbeur.
1. Écrivez le texte extrait dans le fichier de sortie.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
