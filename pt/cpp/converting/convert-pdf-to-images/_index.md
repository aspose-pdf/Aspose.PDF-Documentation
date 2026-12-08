---
title: Converter PDF em imagens em C++
linktitle: Converter PDF em imagens
type: docs
weight: 40
url: /pt/cpp/convert-pdf-to-images/
description: Renderizar páginas PDF como BMP, GIF, JPEG, PNG ou TIFF multiframe e exportar arquivos SVG.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF para imagens usando C++
Abstract: Renderizar cada página PDF em arquivos de imagem raster numerados a 300 DPI ou criar um único TIFF multiframe. Exemplos adicionais configuram uma fonte de fallback PNG e exportam SVG sem compactação ZIP.
---

Renderizar páginas PDF como BMP, GIF, JPEG, PNG ou TIFF multiframe e exportar arquivos SVG.

Configure o SDK do Aspose.PDF for C++ antes de executar estas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiro quaisquer diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transmitidas para outros exemplos.

## Renderizar cada página de PDF como BMP

Renderize todas as páginas a 300 DPI com BmpDevice. Cada nome de arquivo anexa o número da página (base 1) e .bmp a outputFile; passe um prefixo como output/page- em vez de um nome completo de arquivo de imagem.

1. Abra o PDF e obtenha sua coleção de Páginas.
1. Crie o dispositivo de imagem com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itere da página 1 até a contagem de páginas e crie um FileStream separado para cada arquivo de saída numerado.
1. Chame o método Process() do dispositivo para a página atual e, em seguida, feche o fluxo de saída.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderizar cada página de PDF como GIF

Renderize todas as páginas a 300 DPI usando GifDevice. Cada nome de arquivo acrescenta o número da página (baseado em 1) e .gif ao outputFile; passe um prefixo como output/page- em vez de um nome completo de arquivo de imagem.

1. Abra o PDF e obtenha sua coleção de Páginas.
1. Crie o dispositivo de imagem com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).}.
1. Itere da página 1 até a contagem de páginas e crie um FileStream separado para cada arquivo de saída numerado.
1. Chame o método Process() do dispositivo para a página atual e, em seguida, feche o fluxo de saída.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderizar cada página PDF como JPEG

Renderize todas as páginas a 300 DPI usando JpegDevice. Cada nome de arquivo anexa o número da página (base 1) e .jpeg a outputFile; passe um prefixo como output/page- em vez de um nome de arquivo de imagem completo.

1. Abra o PDF e obtenha sua coleção de Páginas.
1. Crie o dispositivo de imagem com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itere da página 1 até a contagem de páginas e crie um FileStream separado para cada arquivo de saída numerado.
1. Chame o método Process() do dispositivo para a página atual e, em seguida, feche o fluxo de saída.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderizar cada página do PDF como PNG

Renderize todas as páginas a 300 DPI com PngDevice. Cada nome de arquivo anexa o número da página (começando em 1) e .png ao outputFile; passe um prefixo como output/page- em vez de um nome de arquivo de imagem completo.

1. Abra o PDF e obtenha sua coleção de Páginas.
1. Crie o dispositivo de imagem com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Itere da página 1 até a contagem de páginas e crie um FileStream separado para cada arquivo de saída numerado.
1. Chame o método Process() do dispositivo para a página atual e, em seguida, feche o fluxo de saída.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Renderizar PNG com uma fonte de fallback

Renderize cada página a 300 DPI após definir RenderingOptions::DefaultFontName como Arial. Certifique-se de que o Arial esteja disponível. Os nomes de saída anexam o número da página e .png ao outputFile.

1. Abra o PDF e crie um [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Crie [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/), definir DefaultFontName como Arial e atribuir as opções ao dispositivo.
1. Percorra todas as páginas, processe cada página em seu fluxo PNG numerado e feche o fluxo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Exportar PDF para SVG

Desative CompressOutputToZipArchive e defina TreatTargetFileNameAsDirectory como true. Passe um diretório de destino como outputFile; este exemplo grava saída SVG em vez de um arquivo ZIP.

1. Abra a entrada PDF como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Defina `CompressOutputToZipArchive` como `false` em [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Defina `TreatTargetFileNameAsDirectory` como `true` em [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passando o caminho de saída e as opções.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## Renderizar todas as páginas em um único TIFF

Renderize as páginas 1 até a contagem de páginas do documento em um único TIFF a 300 DPI. Utilize compactação LZW, profundidade de cor padrão e SkipBlankPages=false para manter as páginas em branco.

1. Abra o PDF e crie [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. Defina Compressão como LZW, Profundidade como Padrão e PularPáginasEmBranco como falso.
1. Crie um [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) e as configurações.
1. Processar o documento da página 1 até a contagem de páginas em um fluxo de saída único e, em seguida, fechá-lo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
