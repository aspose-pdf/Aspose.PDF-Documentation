---
title: Converter outros formatos de arquivo para PDF em C++
linktitle: Converter outros formatos de arquivo para PDF
type: docs
weight: 80
url: /pt/cpp/convert-other-files-to-pdf/
description: Converter texto, LaTeX, Markdown, PostScript, XPS e XML com folhas de estilo XSL-FO para PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gerar PDFs a partir de texto, LaTeX, Markdown e XPS em C++
Abstract: Aprenda a criar PDFs a partir de texto simples ou pré-formatado, LaTeX, Markdown, PostScript, XPS e XML com Aspose.PDF for C++. Os exemplos abordam quebras de página, pastas personalizadas de fontes PostScript e conversão de XML com uma folha de estilo XSL-FO.
---

Crie documentos PDF a partir de texto, marcação e formatos de descrição de páginas com Aspose.PDF for C++. Utilize opções de carregamento específicas por formato para LaTeX, Markdown, PostScript, XPS e XML com uma folha de estilo XSL-FO, ou construa parágrafos PDF a partir de arquivos de texto.

## Converter texto simples para PDF

Ler um arquivo de texto inteiro e colocar seu conteúdo em um fragmento de texto PDF.

1. Leia o arquivo de entrada com System::IO::File::ReadAllText().
1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contendo o texto.
1. Adicione o fragmento à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## Converter texto pré-formatado com quebras de página

Processar um arquivo de texto linha por linha usando uma fonte monoespaçada e marcadores explícitos de alimentação de página.

Garanta que a fonte Courier New esteja disponível. Uma linha que começa com uma quebra de página é tratada como um marcador de quebra de página; qualquer outro texto nessa linha não é adicionado. Nesse marcador, o processamento é interrompido se a contagem de páginas já for maior que 3.

1. Leia o arquivo de entrada com System::IO::File::ReadAllLines().
1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Defina margens esquerda e direita e configurar uma fonte Courier New de 12 pontos por meio de [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/).
1. Percorra as linhas e verifique a presença de um caractere de avanço de página no início.
1. Adicione uma página e reaplique o formato quando um marcador de alimentação de página for encontrado, sujeito à proteção de contagem de páginas da fonte.
1. Para outras linhas, adicione um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) à página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## Converter LaTeX para PDF

Carregue a fonte LaTeX com opções específicas de formato e salve-a como PDF.

1. Create [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/).
1. Construa um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com o caminho do arquivo de entrada e as opções de carregamento.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Converter Markdown para PDF

Carregue a fonte Markdown com opções específicas de formato e salve-a como PDF.

1. Crie [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/).
1. Construa um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com o caminho do arquivo de entrada e as opções de carregamento.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## Converter PostScript para PDF

Carregue a fonte PostScript com opções específicas de formato e salve-a como PDF.

1. Crie [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Construa um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com o caminho do arquivo de entrada e as opções de carregamento.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Converter PostScript com pastas de fontes personalizadas

Fornecer pastas de busca de fontes ao carregar um arquivo PostScript.

Substitua os caminhos de pasta do Windows de exemplo por diretórios disponíveis no seu sistema. O nome do arquivo de origem e a função mantêm o erro de ortografia "avdanced" do exemplo fornecido.

1. Crie [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Crie um array contendo os caminhos das pastas de fontes.
1. Atribua o array a FontsFolders.
1. Construa uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) a partir do caminho de entrada e das opções.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Converter XPS em PDF

Carregue a fonte XPS com opções específicas por formato e salve como PDF.

1. Crie [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/).
1. Construa uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com o caminho do arquivo de entrada e as opções de carregamento.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Converter XML com uma folha de estilo XSL-FO {#convert-xml-with-an-xsl-fo-stylesheet}

Carregar XML com uma folha de estilos XSLT complementar por meio de XslFoLoadOptions.

Forneça tanto o XML quanto seu arquivo XSLT correspondente. A substituição de caminho espera minúsculas .xml; os erros de análise estão configurados para gerar uma exceção imediatamente.

1. Derive the stylesheet path by replacing .xml in the input path with .xslt.
1. Crie [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) com o caminho da folha de estilo.
1. Defina ParsingErrorsHandlingType como ThrowExceptionImmediately.
1. Construa um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) a partir do XML e das opções.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
