---
title: Converter PDF em outros formatos de arquivo em C++
linktitle: Converter PDF em Outros Formatos
type: docs
weight: 90
url: /pt/cpp/convert-pdf-to-other-formats/
description: Exportar PDFs para EPUB, TeX, texto, XPS, XML, Markdown e MobiXML.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF em Outros Formatos usando C++
Abstract: Exportar PDFs com opções de salvamento específicas por formato ou valores de SaveFormat. O exemplo de texto processa apenas a página 1, enquanto o exemplo com XML espera entrada de PDF marcada.
---

Exportar PDFs para EPUB, TeX, texto, XPS, XML, Markdown e MobiXML.

Configure o SDK do Aspose.PDF for C++ antes de executar estas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiramente quaisquer diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transferidas para outros exemplos.

## Converter PDF em EPUB

Use SaveFormat::Epub com as configurações padrão de exportação EPUB do SDK.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione o [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) mostrado abaixo.
1. Exporte o documento com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Converter PDF para TeX

Salve o PDF com TeXSaveOptions.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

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

## Exportar texto da primeira página

Use TextDevice para processar apenas a página 1 no fluxo de saída. A entrada deve conter pelo menos uma página; este exemplo não extrai texto das páginas subsequentes.

1. Abra o PDF de entrada e crie um [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/).
1. Abra o FileStream de saída no modo de criação.
1. Passe as páginas [1] e o fluxo para [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process(), e, em seguida, feche o fluxo.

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

## Converter PDF para XPS

Defina XpsSaveOptions::UseEmbeddedTrueTypeFonts como true antes de salvar.

1. Abra o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). da entrada PDF.
1. Crie [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Defina `UseEmbeddedTrueTypeFonts` como `true` em [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, passando o caminho de saída e as opções.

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

## Converter PDF etiquetado para XML

Use SaveFormat::Xml com uma entrada PDF com marcação. Este é um exemplo de exportação de documento, não um fluxo de trabalho de OCR nem um mapeamento arbitrário de esquema XML.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione o [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) mostrado abaixo.
1. Exporte o documento com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Converter PDF para Markdown

Defina ResourcesDirectoryName como images e UseImageHtmlTag como true em MarkdownSaveOptions.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Defina `ResourcesDirectoryName` como `u"images"` em [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Defina `UseImageHtmlTag` como `true` em [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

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

## Converter PDF para MobiXML

Use SaveFormat::MobiXml para exportar o conteúdo MobiXML.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione o [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) mostrado abaixo.
1. Exporte o documento com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Guias de conversão relacionados

- Conversão [PDF ](/pdf/pt/cpp/converting/)
