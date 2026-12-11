---
title: Reemplazar imágenes en PDF en C++
linktitle: Reemplazar imágenes
type: docs
weight: 40
url: /es/cpp/replace-image-in-existing-pdf-file/
description: Reemplazar un recurso de imagen o la primera ubicación de imagen detectada en la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Actualizar recursos de imágenes PDF y ubicaciones en C++
Abstract: Aprenda cómo reemplazar el primer recurso de imagen o la primera ubicación de imagen detectada en una página PDF con Aspose.PDF for C++. Ambos ejemplos cargan un JPEG de reemplazo desde el directorio de entrada PDF y guardan el documento actualizado.
---

Reemplazar un recurso de imagen o la primera ubicación de imagen detectada en la primera página PDF usando Aspose.PDF for C++.

## Reemplazar un recurso de imagen

La entrada debe contener un recurso de imagen en el índice 1 de la página 1. Reemplazar un recurso puede afectar a cada ubicación que use ese recurso.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra sample_new.jpg del directorio de entrada PDF.
1. Seleccione la primera página [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) y llamar a [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cierre el flujo de imagen de reemplazo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## Reemplazar la primera ubicación de imagen detectada.

Si no se encuentra ninguna ubicación, el PDF se guarda sin reemplazo. El ejemplo abre el archivo de reemplazo antes de buscar ubicaciones.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra sample_new.jpg del directorio de entrada PDF.
1. Visitar la página 1 con [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Si existe una ubicación, llame a [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) en el primer [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) con el flujo.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cierre el flujo de imagen de reemplazo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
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


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
