---
title: Convertir y validar PDF/E en C++
linktitle: Convertir PDF a PDF/E
type: docs
weight: 110
url: /es/cpp/convert-pdf-to-pdfe/
description: Convertir PDFs a PDF/E-1 y validar documentos contra el estándar PDF/E-1.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a PDF/E usando C++
Abstract: Convertir un documento a PDF/E-1 con un informe de conversión. Validar un PDF existente contra PDF/E-1 e imprimir el resultado sin modificarlo.
---

Convertir PDFs a PDF/E-1 y validar documentos contra el estándar PDF/E-1.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Proporcione un archivo de entrada existente y una ruta de destino escribible; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a otros ejemplos.

Los ejemplos de conversión utilizan `ConvertErrorAction::Delete`, que pueden eliminar elementos que no pueden ajustarse al estándar seleccionado. Revise el registro de conversión y valide el PDF guardado antes de confiar en su cumplimiento. Los ejemplos no verifican el valor de retorno de `Convert()`.

## Convertir PDF a PDF/E-1

Utilice PdfFormat::PDF_E_1, escriba un informe de conversión .log.xml y guarde el PDF resultante.

1. Abra el PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive la ruta del informe `.log.xml` a partir de `outputFile`.
1. Convierta a `PdfFormat::PDF_E_1` con [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) y `ConvertErrorAction::Delete`.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Validar el cumplimiento de PDF/E-1

Llamar a Validate() para PDF_E_1 e imprimir su resultado Booleano. outputFile nombra el informe de validación, no un PDF convertido. El documento de entrada no se guarda ni se modifica.

1. Abra el PDF de entrada.
1. Llame a [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) con la ruta del informe y [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. Imprima si el documento cumple.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

