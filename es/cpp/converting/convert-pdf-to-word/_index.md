---
title: Convertir PDF a DOC y DOCX en C++
linktitle: Convertir PDF a Word
type: docs
weight: 10
url: /es/cpp/convert-pdf-to-word/
description: Exportar PDFs a DOC o DOCX y configurar el reconocimiento de texto, los finales de línea, el reconocimiento de viñetas y la resolución de imagen.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a Word usando C++
Abstract: Crear archivos DOC y DOCX con DocSaveOptions. Los ejemplos separados configuran el reconocimiento de flujo mejorado, los retornos de fin de línea, el reconocimiento de viñetas y la resolución de imágenes de 300 DPI.
---

Exportar PDFs a DOC o DOCX y configurar el reconocimiento de texto, los finales de línea, el reconocimiento de viñetas y la resolución de imagen.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Proporcione un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

## Convertir PDF a DOC

Seleccione DocSaveOptions::DocFormat::Doc para la salida DOC de Word.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Format` a `DocSaveOptions::DocFormat::Doc` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDoc(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::Doc);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF a DOCX

Seleccione DocSaveOptions::DocFormat::DocX para salida DOCX.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Format` a `DocSaveOptions::DocFormat::DocX` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		document->Save(outputFile, options);
	}
}
```

## Usar reconocimiento de flujo mejorado

Establezca RecognitionMode::EnhancedFlow para configurar cómo el conversor reconstruye el texto continuo.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Format` a `DocSaveOptions::DocFormat::DocX` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Mode` a `DocSaveOptions::RecognitionMode::EnhancedFlow` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxEnhancedFlow(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_Mode(DocSaveOptions::RecognitionMode::EnhancedFlow);
		document->Save(outputFile, options);
	}
}
```

## Agregar retornos al final de las líneas

Establezca AddReturnToLineEnd en true al exportar DOCX.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Format` a `DocSaveOptions::DocFormat::DocX` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `AddReturnToLineEnd` a `true` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithLineBreaks(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_AddReturnToLineEnd(true);
		document->Save(outputFile, options);
	}
}
```

## Reconocer viñetas

Activar RecognizeBullets para la salida DOCX.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Format` a `DocSaveOptions::DocFormat::DocX` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `RecognizeBullets` a `true` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithBullets(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_RecognizeBullets(true);
		document->Save(outputFile, options);
	}
}
```

## Establecer la resolución de la imagen DOCX

Establezca ImageResolutionX e ImageResolutionY a 300 para las imágenes exportadas.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `Format` a `DocSaveOptions::DocFormat::DocX` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `ImageResolutionX` a `300` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Establezca `ImageResolutionY` a `300` en [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_ImageResolutionX(300);
		options->set_ImageResolutionY(300);
		document->Save(outputFile, options);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

