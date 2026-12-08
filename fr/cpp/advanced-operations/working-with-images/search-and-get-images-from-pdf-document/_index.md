---
title: Inspecter les images dans PDF en C++
linktitle: Obtenir et rechercher des images
type: docs
weight: 50
url: /fr/cpp/search-and-get-images-from-pdf-document/
description: Inspecter les dimensions, coordonnées, résolution, types de couleurs et transformations de dessin du placement des images sur la première page PDF avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire la géométrie, la résolution et les types de couleurs des images PDF en C++
Abstract: Découvrez comment inspecter les coordonnées, dimensions, résolution et types de couleurs du placement des images avec Aspose.PDF for C++. Les exemples suivent également les matrices de dessin pour calculer les tailles d’images affichées et la résolution effective sur la première page.
---

Inspecter les dimensions, coordonnées, résolution, types de couleurs et transformations de dessin du placement des images sur la première page PDF avec Aspose.PDF for C++.

## Lire les paramètres de placement d’images

Les dimensions et les coordonnées de placement sont exprimées en points PDF plutôt qu’en pixels de l’image source. Le paramètre outputFile n’est pas utilisé ; les résultats sont écrits dans la console.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Accéder à la page 1 via [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Parcourez chaque [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Lisez la largeur, la hauteur et les coordonnées du coin inférieur gauche du [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) de placement.
1. Lisez la résolution horizontale et verticale et afficher les résultats.

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## Compter les types de couleurs de placement d’image

Compte les placements détectés ; ainsi, une ressource d’image unique peut être comptée plusieurs fois. Les résultats NoirEtBlanc et Indéfini sont inclus dans le total, mais pas dans les compteurs de chaque catégorie. Le paramètre outputFile n’est pas utilisé.

1. Ouvrez le fichier d’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Consulter la page 1 avec [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Lisez [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) à partir de chaque placement [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Comptez les valeurs [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) Niveaux de gris et Rgb.
1. Affichez le nombre total de placements et les deux compteurs de catégories.

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## Examinez les matrices de dessin et la résolution effective.

Cet exemple examine les appels d’images directes dans le flux de contenu de la première page. Il ne traverse pas récursivement les objets Form X ni ne signale les images intégrées. Le paramètre outputFile n’est pas utilisé.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)..
1. Sélectionnez la page 1 et récupérez son [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)..
1. Initialisez une pile avec une identité [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. Surveiller les opérateurs [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) et [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) et appliquer les transformations [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/).
1. Pour chaque opérateur [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) nommant une ressource image, calculer la largeur et la hauteur affichées à partir de la matrice.
1. Ignorer les résultats de taille nulle et calculer la résolution comme la taille en pixels multipliée par 72 et divisée par la taille affichée.
1. Affichez le nom de la ressource, la taille affichée et la résolution effective.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
