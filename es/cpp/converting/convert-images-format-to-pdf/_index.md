---
title: Convertir formatos de imagen a PDF en C++
linktitle: Convertir imágenes a PDF
type: docs
weight: 60
url: /es/cpp/convert-images-format-to-pdf/
description: Convertir imágenes BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM y SVG a PDF en C++ usando Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear PDFs a partir de imágenes raster y vectoriales en C++
Abstract: Aprende cómo convertir imágenes BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM y SVG a PDF con Aspose.PDF for C++. Los ejemplos utilizan la colocación de imágenes o opciones de carga específicas de formato y demuestran el ajuste del tamaño de página a partir de un JPEG y el ajuste del tamaño de página SVG.
---

Convierta archivos de imagen en documentos PDF con Aspose.PDF for C++. Estos ejemplos colocan imágenes en páginas PDF o cargan formatos vectoriales con opciones dedicadas. También cubren el ajuste del tamaño de página SVG y las dimensiones de página derivadas de un mapa de bits JPEG.

## Convertir BMP a PDF

Coloque una imagen BMP en una página en un nuevo documento PDF.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agregue una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y establece su propiedad File a la ruta de la imagen de entrada.
1. Añada la imagen a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Convertir JPEG a PDF

Coloque una imagen JPEG en una página de un nuevo documento PDF.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y añade una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y establece su propiedad File a la ruta de la imagen de entrada.
1. Añada la imagen a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Establecer dimensiones de página de PDF a partir de un JPEG

Utilice un mapa de bits para obtener las dimensiones del JPEG y configure el tamaño de página y los márgenes de PDF.

El origen agrega el mismo objeto de imagen dos veces; se mantiene a continuación en lugar de corregirse silenciosamente. Revise la salida si necesita una única colocación de imagen. Las dimensiones de píxeles del mapa de bits se asignan directamente a las dimensiones de página de PDF; el ejemplo no calcula el tamaño de la página a partir de los DPI de la imagen.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agrega una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Abra el archivo de imagen y crea un System::Drawing::Bitmap.
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y añádelo a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Establezca la altura y anchura de [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) a partir de las dimensiones del bitmap.
1. Establezca todos los márgenes de la página a cero.
1. Agregue la imagen a la colección de párrafos nuevamente, como se muestra en la fuente suministrada.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Convertir PNG a PDF

Coloca una imagen PNG en una página en un nuevo PDF documento.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agrega una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y establezca su propiedad File en la ruta de la imagen de entrada.
1. Agregue la imagen a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## Convertir EMF a PDF

Coloque una imagen EMF en una página de un nuevo PDF documento.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agrega una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y establezca su propiedad File a la ruta de la imagen de entrada.
1. Agregue la imagen a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Convertir DICOM a PDF {#convert-dicom-to-pdf}

Coloque una imagen DICOM en una página en un nuevo documento PDF.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y añade una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y establezca su propiedad File en la ruta DICOM.
1. Establezca FileType a ImageFileType::Dicom.
1. Añada la imagen a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## Convertir TIFF a PDF a través de un flujo

Cargar un bitmap TIFF y pasar sus datos de imagen a una imagen PDF a través de un flujo de memoria.

Este ejemplo crea una página PDF y no itera sobre los fotogramas TIFF. No es un ejemplo de exportar cada fotograma de un TIFF multipágina.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agrega una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Abra el TIFF de entrada como un flujo legible y construya un System::Drawing::Bitmap.
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y un System::IO::MemoryStream.
1. Guarde el bitmap en el flujo de memoria usando codificación TIFF.
1. Establezca el ImageStream de la imagen y agréguelo a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## Convertir CGM a PDF

Cargue la fuente CGM con opciones específicas de formato y guárdela como PDF.

1. Cree [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/).
1. Construya un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la ruta del archivo de entrada y las opciones de carga.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir SVG a PDF {#convert-svg-to-pdf}

Cargue la fuente SVG con opciones específicas del formato y guárdela como PDF.

1. Cree [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Construye un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la ruta del archivo de entrada y las opciones de carga.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir SVG con ajuste de tamaño de página

Habilita el ajuste automático del tamaño de página y selecciona el motor de conversión SVG utilizado por el ejemplo suministrado.

1. Cree [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Establezca AdjustPageSize a true.
1. Establezca ConversionEngine a SvgLoadOptions::ConversionEngines::NewEngine.
1. Construya un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) a partir del camino SVG y las opciones.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
