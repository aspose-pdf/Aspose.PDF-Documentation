---
title: Convertir PDF a PDF/A en C++
linktitle: Convertir PDF a PDF/A
type: docs
weight: 100
url: /es/cpp/convert-pdf-to-pdfa/
description: Convertir PDFs a PDF/A-1b, PDF/A-3a, o PDF/A-4 con registro, sustitución de fuentes, archivos adjuntos y etiquetado automático.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF a PDF/A usando C++
Abstract: Crear PDF/A salida con informes de conversión y sustitución opcional de fuentes, incrustación de adjuntos o etiquetado automático. Un ejemplo separado valida PDF/A-1b sin guardar un PDF convertido.
---

Convertir PDFs a PDF/A-1b, PDF/A-3a o PDF/A-4 con registro, sustitución de fuentes, archivos adjuntos y etiquetado automático.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Pase un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se trasladan a los demás ejemplos.

Los ejemplos de conversión usan `ConvertErrorAction::Delete`, que pueden eliminar elementos que no pueden ajustarse al estándar seleccionado. Revise el registro de conversión y valide el PDF guardado antes de confiar en su cumplimiento. Los ejemplos no verifican el valor de retorno de `Convert()`.

## Convertir PDF a PDF/A-1b

Convertir a PDF_A_1B y escribir un .log.xml informe de conversión junto a la salida PDF.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive la ruta del informe `.log.xml` a partir de `outputFile`.
1. Seleccione `PdfFormat::PDF_A_1B` para [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) y use `ConvertErrorAction::Delete`.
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

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Sustituir una fuente faltante

Intente encontrar AgencyFB. Si falta, registre una SimpleFontSubstitution de AgencyFB a Arial antes de convertir a PDF/A-1b. Asegúrese de que Arial esté instalado.

1. Encuentre AgencyFB con [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/). Si falta, agregue un [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) de AgencyFB a Arial.
1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive la ruta del informe de conversión y seleccione `PdfFormat::PDF_A_1B`.
1. Llame a [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) con el formato seleccionado y `ConvertErrorAction::Delete`.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Convertir PDF con un adjunto

Abra attachmentFile, incrústelo con su nombre de archivo original y la descripción Image attachment, luego conviértalo a PDF_A_3A. Mantenga el attachment stream disponible hasta guardar.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive la ruta del informe de conversión y abra `attachmentFile` como un flujo legible.
1. Cree un [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) con el nombre original del archivo adjunto y añadirlo al [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/). del documento.
1. Convierta a `PdfFormat::PDF_A_3A` con [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Activar etiquetado automático

Configure PdfFormatConversionOptions para PDF_A_1B, habilite AutoTaggingSettings y elija HeadingRecognitionStrategy::Auto antes de la conversión.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) con la ruta del informe, `PDF_A_1B` y `ConvertErrorAction::Delete`.
1. Cree [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), establecer `EnableAutoTagging` a `true`, y seleccionar `HeadingRecognitionStrategy::Auto`.
1. Asigne la configuración de etiquetado a las opciones de conversión y pasa las opciones a [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Convertir PDF a PDF/A-4

Convertir primero a PDF versión 2.0 y luego a PDF_A_4. El ejemplo escribe informes .pdf20.log.xml y .log.xml separados.

1. Abra la entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derivar rutas de informe separadas `.pdf20.log.xml` y `.log.xml` desde `outputFile`.
1. Llame a [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) para `PdfFormat::v_2_0`, luego para `PdfFormat::PDF_A_4`, utilizando `ConvertErrorAction::Delete` para ambas llamadas.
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

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Validar PDF/A-1b cumplimiento

Llama a Validate() para PDF_A_1B e imprime su resultado Boolean. Aquí outputFile es la ruta del informe de validación, no un archivo PDF; el ejemplo no modifica ni guarda el PDF de entrada.

1. Abra la entrada PDF.
1. Llame [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) con la ruta del informe y [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B.
1. Imprima si la validación tuvo éxito.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)
- [Eliminar PDF/A Información de cumplimiento](/pdf/es/cpp/convert-pdfa-to-pdf/)

