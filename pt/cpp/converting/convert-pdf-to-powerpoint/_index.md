---
title: Converter PDF em PowerPoint em C++
linktitle: Converter PDF em PowerPoint
type: docs
weight: 50
url: /pt/cpp/convert-pdf-to-powerpoint/
description: Exportar PDFs para PPTX com configurações padrão, slides baseados em imagens ou uma resolução de imagem configurada.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF para PowerPoint usando C++
Abstract: Usar PptxSaveOptions para exportar o conteúdo de PDF para PowerPoint. Comparar a saída padrão com slides baseados em imagens e uma configuração separada de resolução de imagem.
---

Exportar PDFs para PPTX com configurações padrão, slides baseados em imagens ou uma resolução de imagem configurada.

Configurar o Aspose.PDF para o SDK do C++ antes de executar essas funções. Passar um arquivo de entrada existente e um caminho de destino gravável; criar primeiro quaisquer diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transitivas entre outros exemplos.

## Converter PDF para PPTX

Salvar o documento usando PptxSaveOptions.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, passando o caminho de saída e as opções.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Exportar os slides como imagens

Defina SlidesAsImages como true para exportar o conteúdo dos slides como imagens.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Defina `SlidesAsImages` como `true` em [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, passando o caminho de saída e as opções.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxSlidesAsImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_SlidesAsImages(true);
		document->Save(outputFile, options);
	}
}
```

## Definir a resolução da imagem PPTX

Defina ImageResolution como 300. Esta variante não ativa SlidesAsImages.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Defina `ImageResolution` como `300` em [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, passando o caminho de saída e as opções.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_ImageResolution(300);
		document->Save(outputFile, options);
	}
}
```

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
