---
title: Extraer imágenes de PDF en C++
linktitle: Extraer imágenes
type: docs
weight: 30
url: /es/cpp/extract-images-from-pdf-file/
description: Guarde una imagen PDF incrustada, extraiga imágenes cuyas ubicaciones se encuentren en una región y lea el texto alternativo de la imagen usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar imágenes PDF y leer texto alternativo en C++
Abstract: Aprenda cómo guardar una imagen incrustada de PDF y filtrar las ubicaciones de imágenes por una región de página con Aspose.PDF for C++. Un ejemplo separado lee el texto alternativo e imprime el primer elemento devuelto para cada ubicación detectada.
---

Guarde una imagen incrustada de PDF, extraiga imágenes cuyas ubicaciones se encuentren en una región y lea el texto alternativo de la imagen usando Aspose.PDF for C++.

## Guardar la primera imagen

La entrada debe contener al menos un recurso de imagen en la página 1. Esto exporta una imagen incrustada, no una página renderizada.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un flujo de archivo de salida.
1. Seleccione el primer recurso [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) en la página 1.
1. Llame a [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) en la imagen con el flujo de salida.
1. Cierre el flujo.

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

## Extraer imágenes colocadas dentro de una región

Por ejemplo, image_index.jpg se convierte en image_1.jpg, image_2.jpg, y así sucesivamente. La función filtra las ubicaciones por sus rectángulos y exporta imágenes incrustadas completas; no recorta los píxeles de la imagen a la región.

1. Exigir un nombre de archivo de salida que contenga el índice de texto literal.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite la página 1 con [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Cree una región [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) desde (0, 0) hasta (590, 590).
1. Verifique si ambas esquinas de colocación inferior izquierda y superior derecha están contenidas en la región.
1. Para cada [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/), coincidente, guarde su [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) en un flujo de salida numerado.
1. Cierre cada flujo de salida.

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

## Leer texto alternativo de la imagen

El parámetro outputFile no se usa: esta función escribe en la consola. Imprime solo el primer elemento de texto alternativo devuelto para cada ubicación. Utilice una versión del SDK que exponga GetAlternativeText().

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite la página 1 con [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Itere a través de los objetos [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) detectados.
1. Llame a [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) en cada [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) con la página.
1. Imprima el primer elemento devuelto, o una cadena vacía si no se devuelve ninguno.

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
