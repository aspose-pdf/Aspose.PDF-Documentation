---
title: Convertir PDF a PDF/X en C++
linktitle: Convertir PDF a PDF/X
type: docs
weight: 115
url: /es/cpp/convert-pdf-to-pdfx/
description: Convertir PDFs a PDF/X-4 usando opciones de conversión, una intención de salida y un perfil ICC opcional.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a PDF/X usando C++
Abstract: Configurar la conversión PDF/X-4 con una intención de salida FOGRA39. El ejemplo usa un perfil ICC cuando el archivo esperado existe al lado del PDF de entrada.
---

Convertir PDFs a PDF/X-4 usando opciones de conversión, una intención de salida y un perfil ICC opcional.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Pase un archivo de entrada existente y una ruta de destino escribible; cree primero cualquier directorio de salida necesario. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

Los ejemplos de conversión utilizan `ConvertErrorAction::Delete`, que puede eliminar elementos que no pueden ajustarse al estándar seleccionado. Revise el registro de conversión y valide el PDF guardado antes de confiar en su cumplimiento. Los ejemplos no verifican el valor de retorno de `Convert()`.

## Convertir PDF a PDF/X-4

Configure la conversión PDF_X_4 y una intención de salida FOGRA39. Si ISOcoated_v2_eci.icc existe junto al PDF de entrada, asígnelo como el perfil ICC; de lo contrario, el ejemplo deja IccProfileFileName sin definir.

1. Abra el PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) con la ruta del informe, `PDF_X_4` y `ConvertErrorAction::Delete`.
1. Si `ISOcoated_v2_eci.icc` existe junto al archivo de entrada, asigne su ruta a `IccProfileFileName`.
1. Establezca `OutputIntent` a un nuevo [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/) inicializado con `FOGRA39`.
1. Pase las opciones a [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)..
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)..

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

