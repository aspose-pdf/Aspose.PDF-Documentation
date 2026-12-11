---
title: Convertir PDF a imágenes en C++
linktitle: Convertir PDF a Imágenes
type: docs
weight: 40
url: /es/cpp/convert-pdf-to-images/
description: Renderizar páginas PDF como BMP, GIF, JPEG, PNG o TIFF multipágina y exportar archivos SVG.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a imágenes usando C++
Abstract: Renderice cada página PDF a archivos de imagen rasterizados numerados a 300 DPI o cree un solo TIFF multipágina. Ejemplos adicionales configuran una fuente de respaldo PNG y exportan SVG sin compresión ZIP.
---

Renderizar páginas PDF como BMP, GIF, JPEG, PNG o TIFF multipágina y exportar archivos SVG.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Pase un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

## Renderiza cada página PDF como BMP

Renderiza todas las páginas a 300 DPI con BmpDevice. Cada nombre de archivo agrega el número de página basado en uno y .bmp a outputFile; pasa un prefijo como output/page- en lugar de un nombre de archivo de imagen completo.

1. Abra el PDF y obtén su colección de Pages.
1. Cree el dispositivo de imagen con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itera desde la página 1 hasta el recuento de páginas y crea un FileStream separado para cada archivo de salida numerado.
1. Llame al método Process() del dispositivo para la página actual, luego cierre el flujo de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderizar cada página PDF como GIF

Renderice todas las páginas a 300 DPI con GifDevice. Cada nombre de archivo agrega el número de página basado en uno y .gif a outputFile; pase un prefijo como output/page- en lugar de un nombre de archivo de imagen completo.

1. Abra el PDF y obtén su colección de Pages.
1. Cree el dispositivo de imagen con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itera desde la página 1 hasta el recuento de páginas y crea un FileStream separado para cada archivo de salida numerado.
1. Llame al método Process() del dispositivo para la página actual, luego cierre el flujo de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderiza cada página de PDF como JPEG

Renderiza todas las páginas a 300 DPI con JpegDevice. Cada nombre de archivo agrega el número de página basado en uno y .jpeg al outputFile; pase un prefijo como output/page- en lugar de un nombre de archivo de imagen completo.

1. Abra el PDF y obtén su colección de Pages.
1. Cree el dispositivo de imagen con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itera desde la página 1 hasta el recuento de páginas y crea un FileStream separado para cada archivo de salida numerado.
1. Llame al método Process() del dispositivo para la página actual, luego cierre el flujo de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderiza cada página PDF como PNG

Renderice todas las páginas a 300 DPI con PngDevice. Cada nombre de archivo agrega el número de página, que comienza en uno, y .png a outputFile; pase un prefijo como output/page- en lugar de un nombre de archivo de imagen completo.

1. Abra el PDF y obtén su colección de Pages.
1. Cree el dispositivo de imagen con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itera desde la página 1 hasta el recuento de páginas y crea un FileStream separado para cada archivo de salida numerado.
1. Llame al método Process() del dispositivo para la página actual, luego cierre el flujo de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderizar PNG con una fuente de respaldo

Renderiza cada página a 300 DPI después de establecer RenderingOptions::DefaultFontName a Arial. Asegúrate de que Arial esté disponible. Los nombres de salida añaden el número de página y .png a outputFile.

1. Abra el PDF y crea un [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Cree [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/), establece DefaultFontName a Arial, y asigna las opciones al dispositivo.
1. Recorra todas las páginas, procesa cada página en su flujo PNG numerado y cierra el flujo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Exportar PDF a SVG

Desactive CompressOutputToZipArchive y establezca TreatTargetFileNameAsDirectory en true. Pase un directorio de destino como outputFile; este ejemplo escribe salida SVG en lugar de un archivo ZIP.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Establezca `CompressOutputToZipArchive` a `false` en [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Establezca `TreatTargetFileNameAsDirectory` a `true` en [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## Renderizar todas las páginas a un TIFF

Renderizar páginas 1 hasta el recuento total de páginas del documento en un solo TIFF a 300 DPI. Utilizar compresión LZW, profundidad de color predeterminada y SkipBlankPages=false para conservar las páginas en blanco.

1. Abra el PDF y crea [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. Establezca Compression a LZW, Depth a Default y SkipBlankPages a false.
1. Cree un [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) y la configuración.
1. Procesa el documento desde la página 1 hasta el número total de páginas en un único flujo de salida y luego ciérralo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

