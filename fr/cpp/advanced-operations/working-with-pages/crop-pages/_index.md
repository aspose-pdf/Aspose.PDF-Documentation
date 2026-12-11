---
title: Rogner les pages PDF en C++
linktitle: Rogner les pages
type: docs
weight: 40
url: /fr/cpp/crop-pages/
description: Modifier les boîtes de page PDF ou rogner la première page jusqu’au premier emplacement d’image détecté à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Définir les boîtes de page PDF et rogner jusqu’aux limites de l’image en C++
Abstract: Découvrez comment modifier les boîtes de page PDF selon un rectangle fourni à l’aide d’Aspose.PDF for C++++. Un autre exemple rogne la première page jusqu’aux limites de son premier emplacement d’image détecté.
---

Modifier les boîtes de page PDF ou rognir la première page jusqu’au premier emplacement d’image détecté à l’aide d’Aspose.PDF for C++++.

## Définir les boîtes de page comme un rectangle

L'exemple laisse la MediaBox inchangée. Les modifications des boîtes de page affectent les régions visibles ou de production et ne suppriment pas le contenu situé en dehors des boîtes.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) à l'aide des coordonnées fournies.
1. Définissez CropBox, TrimBox, ArtBox et BleedBox sur la première [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## Rogner jusqu’au premier emplacement d’image

Cela rogne uniquement jusqu’au premier emplacement d’image ; il ne calcule pas de boîte englobante pour l’ensemble du texte, des images ou d’autres contenus.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) et traiter la page 1.
1. Si un emplacement d’image existe, assigner son rectangle à la [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox de la première page.
1. Sinon, afficher un message indiquant qu’aucune image n’a été trouvée.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
