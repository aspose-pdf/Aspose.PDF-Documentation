---
title: Convertir PDF a otros formatos de archivo en C++
linktitle: Convertir PDF a Otros Formatos
type: docs
weight: 90
url: /es/cpp/convert-pdf-to-other-formats/
description: Exportar PDFs a EPUB, TeX, texto, XPS, XML, Markdown y MobiXML.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a otros formatos usando C++
Abstract: Exportar PDFs con opciones de guardado específicas del formato o valores de SaveFormat. El ejemplo de texto procesa solo la página 1, mientras que el ejemplo XML espera una entrada PDF etiquetada.
---

Exportar PDFs a EPUB, TeX, texto, XPS, XML, Markdown y MobiXML.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Proporcione un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se transfieren a otros ejemplos.

## Convertir PDF a EPUB

Usa SaveFormat::Epub con la configuración predeterminada de exportación EPUB del SDK.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione el [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) que se muestra a continuación.
1. Exporte el documento con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## Convertir PDF a TeX

Guarda el PDF con TeXSaveOptions.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Exportar texto de la primera página

Utilice TextDevice para procesar solo la página 1 en el flujo de salida. La entrada debe contener al menos una página; este ejemplo no extrae texto de páginas posteriores.

1. Abra la entrada PDF y crea un [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/).
1. Abra el FileStream de salida en modo de creación.
1. Pase Pages[1] y el flujo a [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process(),, luego cierre el flujo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## Convertir PDF a XPS

Establezca XpsSaveOptions::UseEmbeddedTrueTypeFonts a true antes de guardar.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Establezca `UseEmbeddedTrueTypeFonts` a `true` en [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## Convertir etiquetado PDF a XML

Utilice SaveFormat::Xml con una entrada etiquetada PDF. Este es un ejemplo de exportación de documento, no un flujo de trabajo OCR ni una asignación arbitraria de esquema XML.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione el [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) que se muestra a continuación.
1. Exporte el documento con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## Convertir PDF a Markdown

Establezca ResourcesDirectoryName a images y UseImageHtmlTag a true en MarkdownSaveOptions.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Establezca `ResourcesDirectoryName` a `u"images"` en [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Establezca `UseImageHtmlTag` a `true` en [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF a MobiXML

Utilice SaveFormat::MobiXml para exportar contenido MobiXML.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione el [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) que se muestra a continuación.
1. Exporte el documento con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

