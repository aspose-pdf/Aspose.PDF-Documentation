---
title: Agregar imágenes a PDF en C++
linktitle: Agregar imágenes
type: docs
weight: 10
url: /es/cpp/add-image-to-existing-pdf-file/
description: Crear PDFs que contengan imágenes utilizando un rectángulo de página, operadores de dibujo, compresión Flate o texto alternativo con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Insertar imágenes en nuevas páginas PDF con C++
Abstract: Aprende cómo crear páginas PDF que contienen imágenes con Aspose.PDF for C++. Los ejemplos utilizan rectángulos de página, operadores de dibujo, compresión Flate y un intento de asignar texto alternativo.
---

Crea PDFs que contienen imágenes usando un rectángulo de página, operadores de dibujo, compresión Flate o texto alternativo con Aspose.PDF for C++.

## Añadir una imagen a una página nueva

En estos cuatro ejemplos, inputFile es un archivo de imagen y la salida es un PDF recién creado.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Defina un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) con coordenadas (20, 730, 120, 830).
1. Llame a [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) en el [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) con la ruta de la imagen de entrada y el rectángulo.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## Dibuje una imagen con operadores PDF

La matriz escala la imagen al ancho de la página y la centra verticalmente. Una imagen alta puede extenderse más allá de los límites de la página.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y abra el flujo de imagen de entrada.
1. Agregue una página y establezca su tamaño a 842 por 595 puntos.
1. Agregue el flujo a [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) y conserve el nombre del recurso devuelto.
1. Calcule la altura de la imagen a ancho de página a partir de la relación de aspecto de píxel [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Agregue los operadores [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), y [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) al contenido de la página.
1. Cierre el flujo de imagen.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Añadir una imagen con compresión Flate

La matriz cuadrada fija puede cambiar la proporción de aspecto mostrada de una imagen no cuadrada.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), abre el flujo de imagen, y añade una página.
1. Agregue la imagen a [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) con [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) configurado en Flate.
1. Agregue [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) y un [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) escalando la imagen a 600 por 600 puntos.
1. Dibuja el recurso nombrado con [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) y restaura el estado gráfico con [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Cierre el flujo de imagen.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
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

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Agregar texto alternativo a una imagen

El ejemplo intenta establecer texto alternativo y reporta si tuvo éxito. No valida el cumplimiento de PDF/UA. Use una versión del SDK que exponga TrySetAlternativeText().

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y añada una página de 842 por 595 puntos.
1. Llame a [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) en el [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) usando un rectángulo que cubra la página.
1. Seleccione el primer recurso [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) y llame a [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) con la descripción y la página.
1. Imprima la bandera de éxito devuelta.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
