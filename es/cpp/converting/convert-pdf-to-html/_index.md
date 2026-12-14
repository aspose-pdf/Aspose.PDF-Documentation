---
title: Convertir PDF a HTML en C++
linktitle: Convertir PDF a HTML
type: docs
weight: 30
url: /es/cpp/convert-pdf-to-html/
description: Exportar PDFs a HTML y configurar carpetas de imágenes, división de páginas, gráficos SVG, imágenes de fondo, marcado del cuerpo, texto y capas.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a HTML usando C++
Abstract: Configure HtmlSaveOptions para la división de páginas, directorios de recursos, gráficos SVG comprimidos y fondos de página PNG. Variantes adicionales exportan solo el marcado del cuerpo, texto transparente y contenido marcado como capas.
---

Exportar PDFs a HTML y configurar carpetas de imágenes, división de páginas, gráficos SVG, imágenes de fondo, marcado del cuerpo, texto y capas.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Proporcione un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se transfieren a otros ejemplos.

## Convertir PDF con opciones HTML predeterminadas

Cree HtmlSaveOptions y guarde el documento con sus configuraciones predeterminadas de exportación HTML.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Elige una carpeta de imágenes

Configure SpecialFolderForAllImages a un directorio html_images junto al archivo de salida.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SpecialFolderForAllImages` en el directorio relativo a la salida descrito arriba en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForAllImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_images");
		document->Save(outputFile, options);
	}
}
```

## Elige una carpeta SVG

Establezca SpecialFolderForSvgImages a un directorio html_svg junto al archivo de salida.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SpecialFolderForSvgImages` en el directorio relativo a la salida descrito arriba en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg");
		document->Save(outputFile, options);
	}
}
```

## Comprimir gráficos SVG

Establezca SpecialFolderForSvgImages a html_svg_compressed junto al archivo de salida y habilite CompressSvgGraphicsIfAny.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `CompressSvgGraphicsIfAny` a `true` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SpecialFolderForSvgImages` al directorio relativo a la salida descrito arriba en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlCompressedSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg_compressed");
		options->set_CompressSvgGraphicsIfAny(true);
		document->Save(outputFile, options);
	}
}
```

## Dividir la salida HTML por página

Activar SplitIntoPages para producir una salida HTML específica de la página.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SplitIntoPages` a `true` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlSplitPages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## Usar fondos de página PNG para imágenes raster

Establecer RasterImagesSavingMode a AsEmbeddedPartsOfPngPageBackground.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `RasterImagesSavingMode` a `HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlPngBackground(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->RasterImagesSavingMode = HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground;
		document->Save(outputFile, options);
	}
}
```

## Exportar solo el contenido del cuerpo

Establezca HtmlMarkupGenerationMode a WriteOnlyBodyContent y habilite SplitIntoPages.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SplitIntoPages` a `true` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `HtmlMarkupGenerationMode` a `HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlBodyContent(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->HtmlMarkupGenerationMode = HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent;
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## Preservar texto transparente

Habilitar SaveTransparentTexts y SaveShadowedTextsAsTransparentTexts.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SaveTransparentTexts` a `true` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `SaveShadowedTextsAsTransparentTexts` a `true` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlTransparentText(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SaveTransparentTexts = true;
		options->SaveShadowedTextsAsTransparentTexts = true;
		document->Save(outputFile, options);
	}
}
```

## Convertir contenido marcado a capas

Habilitar ConvertMarkedContentToLayers para la exportación HTML.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Establezca `ConvertMarkedContentToLayers` a `true` en [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlLayers(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_ConvertMarkedContentToLayers(true);
		document->Save(outputFile, options);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

