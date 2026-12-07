---
title: Convertir PDF a hojas de cálculo en C++
linktitle: Convertir PDF a hojas de cálculo
type: docs
weight: 20
url: /es/cpp/convert-pdf-to-excel/
description: Exportar PDFs a XLSX, XLSM, CSV, ODS o SpreadsheetML y configurar las opciones de hoja de cálculo y de columnas.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a hojas de cálculo usando C++
Abstract: Seleccione los formatos de salida de hoja de cálculo con ExcelSaveOptions. Las variantes XLSX solicitan una columna inicial en blanco o menos hojas de cálculo, mientras que otros ejemplos exportan XLSM, CSV, ODS y SpreadsheetML 2003.
---

Exportar PDFs a XLSX, XLSM, CSV, ODS o SpreadsheetML y configurar las opciones de hoja de cálculo y de columnas.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Pase un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

## Convertir PDF a XLSX

Seleccione ExcelSaveOptions::ExcelFormat::XLSX.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::XLSX` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsx(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	document->Save(outputFile, options);
}
}
```

## Insertar una primera columna en blanco

Establezca InsertBlankColumnAtFirst a true para la salida XLSX.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::XLSX` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `InsertBlankColumnAtFirst` a `true` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxWithBlankColumn(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_InsertBlankColumnAtFirst(true);
	document->Save(outputFile, options);
}
}
```

## Minimizar el número de hojas de cálculo

Establezca MinimizeTheNumberOfWorksheets a true para la salida XLSX. El ejemplo solicita menos hojas de cálculo sin combinar manualmente el contenido de las hojas.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::XLSX` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `MinimizeTheNumberOfWorksheets` a `true` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxSingleWorksheet(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_MinimizeTheNumberOfWorksheets(true);
	document->Save(outputFile, options);
}
}
```

## Convertir PDF a XLSM

Seleccione ExcelFormat::XLSM. Este ejemplo no agrega macros VBA.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::XLSM` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsm(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSM);
	document->Save(outputFile, options);
}
}
```

## Convertir PDF a CSV

Seleccione ExcelFormat::CSV para guardar la salida tabular.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Create [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::CSV` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToCsv(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::CSV);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF a ODS

Seleccione ExcelFormat::ODS para la salida de hoja de cálculo OpenDocument.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::ODS` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToOds(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::ODS);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF a SpreadsheetML

Seleccione ExcelFormat::XMLSpreadSheet2003 para el formato de hoja de cálculo XML.

1. Abra el PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Establezca `Format` a `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003` en [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), pasando la ruta de salida y las opciones.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSpreadsheetMl(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003);
		document->Save(outputFile, options);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

