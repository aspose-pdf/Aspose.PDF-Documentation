---
title: Converter OFD, EPS e PCL para PDF em C++
linktitle: Converter OFD, EPS e PCL para PDF
type: docs
weight: 85
url: /pt/cpp/convert-additional-files-to-pdf/
description: Carregar arquivos OFD, EPS e PCL com opções específicas do formato e salvá-los como PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar OFD, EPS e PCL para PDF usando C++
Abstract: Usar opções de carregamento dedicadas para entradas OFD e PCL ou opções de carregamento PostScript para EPS. O exemplo de PCL permite a supressão de erros antes de salvar o PDF.
---

Carregar arquivos OFD, EPS e PCL com opções específicas do formato e salvá-los como PDF.

Configurar o Aspose.PDF para o SDK do C++ antes de executar essas funções. Passar um arquivo de entrada existente e um caminho de destino gravável; criar primeiro os diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transportadas para outros exemplos.

Para texto, LaTeX, Markdown, PostScript, XPS e XML com XSL-FO, consulte [Converter Outros Formatos de Arquivo em PDF](/pdf/pt/cpp/convert-other-files-to-pdf/).

## Converter OFD para PDF

Utilize OfdLoadOptions para carregar o documento OFD.

1. Crie [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/).
1. Carregue `inputFile` em uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando as opções de carregamento.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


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

## Converter EPS para PDF

Usar PsLoadOptions para carregar o documento Encapsulated PostScript.

1. Crie [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Carregue `inputFile` em um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando as opções de carregamento.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Converter PCL para PDF

Defina PclLoadOptions::SupressErrors como true antes de carregar o arquivo PCL. O exemplo fornecido suprime erros de conversão PCL.

1. Crie [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Defina `SupressErrors` como `true` em [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Carregue `inputFile` em um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando as opções de carregamento.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
