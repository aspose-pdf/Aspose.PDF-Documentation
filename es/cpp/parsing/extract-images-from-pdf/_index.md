---
title: Extraer imágenes de PDF en C++
linktitle: Extraer imágenes de PDF
type: docs
weight: 20
url: /es/cpp/extract-images-from-the-pdf-file/
description: Guardar un recurso de imagen incrustado en una página de un PDF como JPEG usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Guardar una Imagen PDF incrustada como JPEG en C++
Abstract: Aprenda cómo acceder al primer recurso de imagen de la primera página de un PDF con Aspose.PDF for C++. El ejemplo guarda ese XImage en un flujo de salida usando la codificación JPEG.
---

Guardar un recurso de imagen incrustado en una página de un PDF como JPEG usando Aspose.PDF for C++.

## Extraer la primera imagen de la página 1

Exporta una imagen de la colección de recursos de la primera página

La entrada debe tener la página 1 y al menos un recurso de imagen en ella. El ejemplo no itera sobre todas las imágenes.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione la página 1 y recupere su primer recurso [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Abra un flujo de salida escribible.
1. Guarde la imagen usando codificación JPEG.
1. Cierre el flujo.

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
