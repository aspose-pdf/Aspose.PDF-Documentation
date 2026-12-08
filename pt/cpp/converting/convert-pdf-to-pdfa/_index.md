---
title: Converter PDF em PDF/A no C++
linktitle: Converter PDF em PDF/A
type: docs
weight: 100
url: /pt/cpp/convert-pdf-to-pdfa/
description: Converter PDFs em PDF/A-1b, PDF/A-3a ou PDF/A-4 com registro de logs, substituição de fontes, anexos e marcação automática.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF em PDF/A usando C++
Abstract: Criar saída PDF/A com relatórios de conversão e substituição opcional de fontes, inclusão de anexos ou marcação automática. Um exemplo separado valida PDF/A-1b sem salvar um PDF convertido.
---

Converter PDFs para PDF/A-1b, PDF/A-3a ou PDF/A-4 com registro em log, substituição de fontes, anexos e marcação automática.

Configure o SDK do Aspose.PDF for C++ antes de executar essas funções. Forneça um arquivo de entrada existente e um caminho de destino gravável; crie primeiro quaisquer diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transmitidas para outros exemplos.

Exemplos de conversão usam `ConvertErrorAction::Delete`, que pode remover elementos que não podem conformar ao padrão selecionado. Revise o log de conversão e valide o PDF salvo antes de confiar em sua conformidade. Os exemplos não verificam o valor retornado de `Convert()`.

## Converter PDF para PDF/A-1b

Converter para PDF_A_1B e escrever um relatório de conversão .log.xml ao lado do PDF de saída.

1. Abra o input PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive o caminho do relatório `.log.xml` a partir de `outputFile`.
1. Selecione `PdfFormat::PDF_A_1B` para [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) e use `ConvertErrorAction::Delete`.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Substituir uma fonte ausente

Tente localizar AgencyFB. Se estiver ausente, registre uma SimpleFontSubstitution de AgencyFB para Arial antes de converter para PDF/A-1b. Certifique-se de que Arial esteja instalado.

1. Encontre AgencyFB com [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).. Se estiver ausente, adicione um [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) de AgencyFB para Arial.
1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive o caminho do relatório de conversão e selecione `PdfFormat::PDF_A_1B`.
1. Chame [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) com o formato selecionado e `ConvertErrorAction::Delete`.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Converter PDF com um anexo

Abra attachmentFile, incorpore-o com o nome de arquivo original e a descrição Image attachment, e, em seguida, converta para PDF_A_3A. Mantenha o fluxo de anexo disponível até a salvamento.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive o caminho do relatório de conversão e abra `attachmentFile` como um fluxo legível.
1. Crie um [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) com o nome original do anexo e adicioná-lo à [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/). do documento.
1. Converta para `PdfFormat::PDF_A_3A` com [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Habilitar marcação automática

Configure PdfFormatConversionOptions para PDF_A_1B, habilite AutoTaggingSettings e escolha HeadingRecognitionStrategy::Auto antes da conversão.

1. Abra a entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) com o caminho do relatório, `PDF_A_1B` e `ConvertErrorAction::Delete`.
1. Crie [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), defina `EnableAutoTagging` como `true` e selecione `HeadingRecognitionStrategy::Auto`.
1. Atribua as configurações de marcação às opções de conversão e passe as opções para [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Converter PDF para PDF/A-4

Converter primeiro para PDF versão 2.0 e, em seguida, para PDF_A_4. O exemplo gera relatórios separados .pdf20.log.xml e .log.xml.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derive separate `.pdf20.log.xml` and `.log.xml` report paths from `outputFile`.
1. Chame [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) para `PdfFormat::v_2_0`, em seguida para `PdfFormat::PDF_A_4`, utilizando `ConvertErrorAction::Delete` para ambas as chamadas.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Validar conformidade com PDF/A-1b

Chame Validate() para PDF_A_1B e imprima seu resultado Booleano. Aqui, outputFile é o caminho do relatório de validação, não um arquivo PDF; o exemplo não modifica nem salva o PDF de entrada.

1. Abra o PDF de entrada.
1. Chame [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) com o caminho do relatório e [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B.
1. Imprima se a validação teve sucesso.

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

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
- [Remover PDF/A Informações de Conformidade](/pdf/pt/cpp/convert-pdfa-to-pdf/)
