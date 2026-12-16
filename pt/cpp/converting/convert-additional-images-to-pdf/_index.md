---
title: Converter GIF, CDR e EMF rasterizado para PDF em C++
linktitle: Converter imagens adicionais para PDF
type: docs
weight: 65
url: /pt/cpp/convert-additional-images-to-pdf/
description: Criar PDFs a partir de arquivos GIF e CDR ou rasterizar EMF para PNG antes de inseri-lo em uma página PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar GIF, CDR e EMF rasterizado para PDF usando C++
Abstract: Inserir um GIF dentro de um retângulo de página fixa, carregar CDR com opções específicas ou rasterizar EMF para um fluxo PNG antes de criar PDF. Esses exemplos complementam o guia existente de conversão de imagens.
---

Criar PDFs a partir de arquivos GIF e CDR ou rasterizar EMF para PNG antes de inseri-lo em uma página PDF.

Configurar o Aspose.PDF para o SDK em C++ antes de executar essas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiramente quaisquer diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transferidas para outros exemplos.

Para BMP, JPEG, PNG, inserção direta de EMF, DICOM, TIFF, CGM e SVG, consulte [Converter Imagens em PDF](/pdf/pt/cpp/convert-images-format-to-pdf/).

## Converter GIF para PDF

Inserir o GIF em uma nova página PDF dentro do retângulo fixo (0, 0, 595, 842). O exemplo não itera pelos quadros da animação.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio e adicionar uma página.
1. Chame [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) com o caminho de entrada e um [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) abrangendo (0, 0, 595, 842).
1. Salve o PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## Converter CDR para PDF

Carregue o arquivo CorelDRAW com CdrLoadOptions e salve o documento resultante como PDF.

1. Crie [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).
1. Carregue `inputFile` em um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando as opções de carregamento.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Rasterizar EMF antes de criar PDF

Renderize o EMF por meio da biblioteca de desenho C++ , codifique o mapa de bits como PNG na memória e adicione esse fluxo a uma imagem PDF. Esse fluxo de trabalho rasteriza a origem em vez de reter o conteúdo vetorial.

1. Carregue o EMF com System::Drawing::Image::FromFile() e construa um mapa de bits.
1. Salve o mapa de bits como PNG em um MemoryStream e redefina sua posição para zero.
1. Crie uma PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/),; atribua o fluxo PNG com Image::set_ImageStream() e adicione a imagem a uma nova página.
1. Salve a PDF enquanto o fluxo de imagem permanecer disponível.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## Guias relacionados de conversão

- [PDF Conversão](/pdf/pt/cpp/converting/)
