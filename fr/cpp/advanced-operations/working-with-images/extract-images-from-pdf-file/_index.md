---
title: Extraire des images à partir de PDF en C++
linktitle: Extraire des images
type: docs
weight: 30
url: /fr/cpp/extract-images-from-pdf-file/
description: Enregistrer une image intégrée dans PDF, extraire les images dont les placements se situent dans une région, et lire le texte alternatif des images à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter les images PDF et lire le texte alternatif en C++
Abstract: Découvrez comment enregistrer une image intégrée dans PDF et filtrer les placements d’images selon une région de page à l’aide d’Aspose.PDF for C++++. Un exemple distinct permet de lire le texte alternatif et d’afficher le premier élément renvoyé pour chaque placement détecté.
---

Enregistrer une image intégrée dans PDF, extraire les images dont les placements se situent dans une région, et lire le texte alternatif des images à l’aide d’Aspose.PDF for C++++.

## Enregistrer la première image

L'entrée doit contenir au moins une ressource image sur la page 1. Cela exporte une image intégrée, et non une page rendue.

1. Ouvrez l'entrée PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un flux de fichier de sortie.
1. Sélectionnez la première ressource [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) sur la page 1.
1. Appelez [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) sur l'image avec le flux de sortie.
1. Fermez le flux.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## Extraire les images placées à l'intérieur d'une région

Par exemple, image_index.jpg devient image_1.jpg, image_2.jpg, etc. La fonction filtre les placements selon leurs rectangles et exporte les images intégrées complètes ; elle ne recadre pas les pixels d'image selon la région.

1. Exiger un nom de fichier de sortie contenant l'index littéral.
1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Afficher la page 1 avec [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Créez une région [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) allant de (0, 0) à (590, 590).
1. Vérifiez si les deux coins d’ancrage inférieur gauche et supérieur droit sont contenus dans la région.
1. Pour chaque [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/), correspondant, enregistrez son [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) dans un flux de sortie numéroté.
1. Fermez chaque flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## Lire le texte alternatif de l’image

Le paramètre outputFile n’est pas utilisé : cette fonction écrit sur la console. Elle n’affiche que le premier élément de texte alternatif renvoyé pour chaque placement. Utilisez une version du SDK exposant GetAlternativeText().

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visiter la page 1 avec [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Parcourez les objets [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) détectés.
1. Appelez [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) sur chaque [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) avec la page.
1. Affichez le premier élément renvoyé, ou une chaîne vide si aucun élément n’est renvoyé.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
