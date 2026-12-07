---
title: Inspeccionar imágenes en PDF en C++
linktitle: Obtener y buscar imágenes
type: docs
weight: 50
url: /es/cpp/search-and-get-images-from-pdf-document/
description: Inspeccionar dimensiones de colocación de la imagen, coordenadas, resolución, tipos de color y transformaciones de dibujo en la primera página PDF con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer la geometría de imagen, resolución y tipos de color de PDF en C++
Abstract: Aprenda cómo inspeccionar las coordenadas, dimensiones, resolución y tipos de color de la ubicación de la imagen con Aspose.PDF for C++. Los ejemplos también siguen las matrices de dibujo para calcular los tamaños de imagen mostrados y la resolución efectiva en la primera página.
---

Inspeccione las dimensiones, coordenadas, resolución, tipos de color y transformaciones de dibujo de la ubicación de la imagen en la primera página PDF con Aspose.PDF for C++.

## Leer los parámetros de ubicación de la imagen

Las dimensiones y coordenadas de la ubicación están en puntos PDF en lugar de píxeles de la imagen de origen. El parámetro outputFile no se usa; los resultados se escriben en la consola.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite la página 1 con [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Itere a través de cada [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Lea el placement [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/): ancho, alto y coordenadas inferior izquierda.
1. Lea la resolución horizontal y vertical e imprima los resultados.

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

## Cuente los tipos de color de la ubicación de la imagen

Esto cuenta las ubicaciones detectadas, por lo que un recurso de imagen puede contabilizarse más de una vez. Los resultados BlackAndWhite y Undefined se incluyen en el total pero no en ninguno de los contadores de categoría. El parámetro outputFile no se utiliza.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite la página 1 con [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Lea [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) de cada colocación [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Cuente los valores [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) en escala de grises y RGB.
1. Imprima el recuento total de colocaciones y los dos recuentos de categoría.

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

## Inspeccionar matrices de dibujo y resolución efectiva

Este ejemplo inspecciona llamadas directas a imágenes en el flujo de contenido de la primera página. No recorre recursivamente Form XObjects ni informa de imágenes incrustadas. El parámetro outputFile no se utiliza.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione la página 1 y recupera su [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Inicialice una pila con una identidad [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. Rastrea los operadores [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) y [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) y aplica las transformaciones [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/).
1. Para cada operador [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) que nombra un recurso de imagen, calcula el ancho y la altura mostrados a partir de la matriz.
1. Omite los resultados de tamaño cero y calcula la resolución como el tamaño del píxel multiplicado por 72 y dividido por el tamaño mostrado.
1. Imprima el nombre del recurso, el tamaño mostrado y la resolución efectiva.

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
