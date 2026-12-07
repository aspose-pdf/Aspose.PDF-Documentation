---
title: Convertir GIF, CDR y EMF rasterizado a PDF en C++
linktitle: Convertir imágenes adicionales a PDF
type: docs
weight: 65
url: /es/cpp/convert-additional-images-to-pdf/
description: Crear PDFs a partir de archivos GIF y CDR o rasterizar EMF a través de PNG antes de colocarlo en una página PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar GIF, CDR y EMF rasterizado a PDF usando C++
Abstract: Coloque un GIF dentro de un rectángulo de página fijo, cargue CDR con opciones dedicadas, o rasterice EMF a un flujo PNG antes de crear PDF. Estos ejemplos complementan la guía existente de conversión de imágenes.
---

Crear PDFs a partir de archivos GIF y CDR o rasterizar EMF a través de PNG antes de colocarlo en una página PDF.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Proporcione un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

Para BMP, JPEG, PNG, colocación directa de EMF, DICOM, TIFF, CGM y SVG, consulte [Convertir imágenes a PDF](/pdf/es/cpp/convert-images-format-to-pdf/).

## Convertir GIF a PDF

Coloque el GIF en una nueva página PDF dentro del rectángulo fijo (0, 0, 595, 842). El ejemplo no itera a través de los fotogramas de animación.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y añada una página.
1. Llame a [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) con la ruta de entrada y un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) que abarque (0, 0, 595, 842).
1. Guarde el PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## Convertir CDR a PDF

Cargar el archivo CorelDRAW con CdrLoadOptions y guardar el documento resultante como PDF.

1. Cree [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).
1. Cargue `inputFile` en un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando las opciones de carga.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Rasteriza EMF antes de crear PDF

Renderiza el EMF a través de la biblioteca de dibujo C++, codifica el mapa de bits como PNG en memoria y agrega ese flujo a una imagen PDF. Este flujo de trabajo rasteriza la fuente en lugar de conservar el contenido vectorial.

1. Cargue el EMF con System::Drawing::Image::FromFile() y construye un mapa de bits.
1. Guarde el bitmap como PNG en un MemoryStream y restablece su posición a cero.
1. Cree un PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), asigna el flujo PNG con Image::set_ImageStream(), y agrega la imagen a una nueva página.
1. Guarde el PDF mientras el flujo de la imagen sigue disponible.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

