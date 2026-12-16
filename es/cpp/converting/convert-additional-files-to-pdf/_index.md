---
title: Convertir OFD, EPS y PCL a PDF en C++
linktitle: Convertir OFD, EPS y PCL a PDF
type: docs
weight: 85
url: /es/cpp/convert-additional-files-to-pdf/
description: Cargar archivos OFD, EPS y PCL con opciones específicas del formato y guardarlos como PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar OFD, EPS y PCL a PDF usando C++
Abstract: Utilice opciones de carga dedicadas para la entrada OFD y PCL o opciones de carga PostScript para EPS. El ejemplo PCL habilita la supresión de errores antes de guardar el PDF.
---

Cargar archivos OFD, EPS y PCL con opciones específicas del formato y guardarlos como PDF.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Pase un archivo de entrada existente y una ruta de destino escribible; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

Para texto, LaTeX, Markdown, PostScript, XPS y XML con XSL-FO, consulte [Convertir otros formatos de archivo a PDF](/pdf/es/cpp/convert-other-files-to-pdf/).

## Convertir OFD a PDF

Usa OfdLoadOptions para cargar el documento OFD.

1. Cree [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/).
1. Cargue `inputFile` en un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando las opciones de carga.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Convertir EPS a PDF

Use PsLoadOptions para cargar el documento Encapsulated PostScript.

1. Cree [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Cargue `inputFile` en un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando las opciones de carga.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Convertir PCL a PDF

Establezca PclLoadOptions::SupressErrors a true antes de cargar el archivo PCL. El ejemplo suministrado suprime los errores de conversión de PCL.

1. Cree [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Establezca `SupressErrors` a `true` en [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Cargue `inputFile` en un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando las opciones de carga.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

