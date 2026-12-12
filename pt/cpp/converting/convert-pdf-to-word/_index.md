---
title: Converter PDF em DOC e DOCX em C++
linktitle: Converter PDF em Word
type: docs
weight: 10
url: /pt/cpp/convert-pdf-to-word/
description: Exportar PDFs para DOC ou DOCX e configurar reconhecimento de texto, quebras de linha, reconhecimento de marcadores e resolução de imagens.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF para Word usando C++
Abstract: Criar arquivos DOC e DOCX com DocSaveOptions. Exemplos separados configuram reconhecimento aprimorado de fluxo, quebras de linha, reconhecimento de marcadores e resolução de imagens em 300 DPI.
---

Exportar PDFs para DOC ou DOCX e configurar reconhecimento de texto, quebras de linha, reconhecimento de marcadores e resolução de imagens.

Configure o SDK do Aspose.PDF for C++ antes de executar essas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiro os diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são herdados pelos outros exemplos.

## Converter PDF para DOC

Selecione DocSaveOptions::DocFormat::Doc para saída Word DOC.

1. Abra o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de entrada PDF.
1. Crie [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Format` para `DocSaveOptions::DocFormat::Doc` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, passando o caminho de saída e as opções.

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

## Converter PDF para DOCX

Selecione DocSaveOptions::DocFormat::DocX para saída em DOCX.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Format` para `DocSaveOptions::DocFormat::DocX` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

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

## Usar reconhecimento de fluxo aprimorado

Defina RecognitionMode::EnhancedFlow para configurar como o conversor reconstrói texto fluente.

1. Abra o input PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Format` como `DocSaveOptions::DocFormat::DocX` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Mode` como `DocSaveOptions::RecognitionMode::EnhancedFlow` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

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

## Adicionar quebras de linha no final das linhas

Defina AddReturnToLineEnd como true ao exportar DOCX.

1. Abra o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de entrada PDF.
1. Crie [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Format` como `DocSaveOptions::DocFormat::DocX` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `AddReturnToLineEnd` como `true` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, passando o caminho de saída e as opções.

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

## Reconhecer balas

Habilitar RecognizeBullets para saída em DOCX.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Format` como `DocSaveOptions::DocFormat::DocX` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `RecognizeBullets` como `true` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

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

## Definir resolução de imagens DOCX

Defina ImageResolutionX e ImageResolutionY como 300 para as imagens exportadas.

1. Abra o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de entrada do PDF.
1. Crie [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `Format` como `DocSaveOptions::DocFormat::DocX` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `ImageResolutionX` como `300` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Defina `ImageResolutionY` como `300` em [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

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

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
