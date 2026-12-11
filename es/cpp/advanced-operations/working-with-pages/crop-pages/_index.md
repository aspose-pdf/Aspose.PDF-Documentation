---
title: Recortar páginas PDF en C++
linktitle: Recortar páginas
type: docs
weight: 40
url: /es/cpp/crop-pages/
description: Cambiar las cajas de página PDF o recortar la primera página a su primera ubicación de imagen detectada usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Establecer las cajas de página PDF y recortar a los límites de la imagen en C++
Abstract: Aprenda cómo cambiar las cajas de página PDF a un rectángulo suministrado con Aspose.PDF for C++. Otro ejemplo recorta la primera página a los límites de su primera ubicación de imagen detectada.
---

Cambiar las cajas de página PDF o recortar la primera página a su primera ubicación de imagen detectada usando Aspose.PDF for C++.

## Establecer las cajas de página como un rectángulo

El ejemplo deja MediaBox sin cambios. Los cambios en las cajas de página afectan las regiones visibles o de producción y no eliminan el contenido fuera de las cajas.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) usando las coordenadas suministradas.
1. Establezca CropBox, TrimBox, ArtBox y BleedBox en el primer [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Recortar a la primera ubicación de imagen

Esto recorta solo a la primera ubicación de imagen; no calcula un cuadro delimitador para todo el texto, imágenes u otro contenido.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) y procese la página 1.
1. Si existe una ubicación de imagen, asigne su rectángulo al primer [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox.
1. De lo contrario, imprima que no se encontraron imágenes.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
