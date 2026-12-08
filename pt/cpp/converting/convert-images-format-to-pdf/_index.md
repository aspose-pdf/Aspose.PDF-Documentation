---
title: Converter formatos de imagem para PDF em C++
linktitle: Converter imagens para PDF
type: docs
weight: 60
url: /pt/cpp/convert-images-format-to-pdf/
description: Converter imagens BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM e SVG para PDF em C++ usando Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar PDFs a partir de imagens rasterizadas e vetoriais em C++
Abstract: Saiba como converter imagens BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM e SVG para PDF com Aspose.PDF for C++. Os exemplos utilizam posicionamento de imagem ou opções de carregamento específicas de formato e demonstram dimensionamento de página a partir do ajuste de tamanho de página para JPEG e SVG.
---

Converte arquivos de imagem em documentos PDF com Aspose.PDF for C++. Esses exemplos posicionam imagens em páginas PDF ou carregam formatos vetoriais com opções dedicadas. Eles também abordam o ajuste do tamanho da página em SVG e as dimensões da página derivadas de um bitmap JPEG.

## Converter BMP para PDF

Coloque uma imagem BMP em uma página em um novo documento PDF.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e defina sua propriedade File como o caminho da imagem de entrada.
1. Adicione a imagem à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Converter JPEG para PDF

Coloque uma imagem JPEG em uma página em um novo documento PDF.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e defina sua propriedade File como o caminho da imagem de entrada.
1. Adicione a imagem à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Definir dimensões da página PDF a partir de um JPEG

Use um mapa de bits para obter as dimensões do JPEG e configurar o tamanho e as margens da página PDF.

A fonte adiciona o mesmo objeto de imagem duas vezes; ele é mantido abaixo em vez de ser corrigido silenciosamente. Revise a saída se precisar de um único posicionamento de imagem. As dimensões de pixels do bitmap são atribuídas diretamente às dimensões da página PDF; o exemplo não calcula o tamanho da página a partir do DPI da imagem.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Abra o arquivo de imagem e crie um System::Drawing::Bitmap.
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e adicione-o à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Defina a altura e a largura do [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) a partir das dimensões do mapa de bits.
1. Defina todas as margens da página como zero.
1. Adicione a imagem novamente à coleção de parágrafos, conforme mostrado na fonte fornecida.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Converter PNG para PDF

Coloque uma imagem PNG em uma página em um novo documento PDF.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e defina sua propriedade File para o caminho da imagem de entrada.
1. Adicione a imagem à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## Converter EMF para PDF

Insira uma imagem EMF em uma página em um novo documento PDF.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e defina sua propriedade File para o caminho da imagem de entrada.
1. Adicione a imagem à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Converter DICOM para PDF {#convert-dicom-to-pdf}

Coloque uma imagem DICOM em uma página em um novo documento PDF.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e defina sua propriedade File para o caminho DICOM.
1. Defina FileType como ImageFileType::Dicom.
1. Adicione a imagem à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## Converter TIFF para PDF por meio de um fluxo

Carregue um mapa de bits TIFF e passe seus dados de imagem para uma imagem PDF por meio de um fluxo de memória.

Este exemplo cria uma página PDF e não itera sobre os quadros do TIFF. Não é um exemplo de exportação de todos os quadros de um TIFF multipágina.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicione uma página com [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Abra o TIFF de entrada como um fluxo legível e construa um System::Drawing::Bitmap.
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e um System::IO::MemoryStream.
1. Salve o mapa de bits no fluxo de memória usando a codificação TIFF.
1. Defina o ImageStream da imagem e adicione-a à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## Converter CGM para PDF

Carregue a fonte CGM com opções específicas de formato e salve-a como PDF.

1. Crie [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/).
1. Construa uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com o caminho do arquivo de entrada e as opções de carregamento.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Converter SVG para PDF {#convert-svg-to-pdf}

Carregue a origem SVG com opções específicas por formato e salve-a como PDF.

1. Crie [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Construa um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com o caminho do arquivo de entrada e as opções de carregamento.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Converter SVG com ajuste de tamanho de página

Habilitar ajuste automático de tamanho de página e selecionar a ferramenta de conversão SVG usada pelo exemplo fornecido.

1. Crie [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Defina AdjustPageSize como true.
1. Defina ConversionEngine como SvgLoadOptions::ConversionEngines::NewEngine.
1. Construa um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) a partir do caminho SVG e das opções.
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
