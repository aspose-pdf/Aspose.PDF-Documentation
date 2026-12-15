---
title: Extrair texto, imagens e anexos do PDF em C++
linktitle: Classe PdfExtractor
type: docs
weight: 80
url: /pt/cpp/pdfextractor-class/
description: Inspeccionar a disponibilidade de conteúdo e extrair texto de página, imagens e anexos de arquivos usando APIs de fachada com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extrair conteúdo e anexos do PDF em C++
Abstract: Usar PdfExtractor para recuperar texto, recursos de imagem e anexos embutidos. Os exemplos demonstram seleção de página, modos de extração, saída em fluxo e verificações de presença de conteúdo.
---

Use [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) para inspecionar a disponibilidade de conteúdo e extrair o texto da página, imagens e anexos de arquivos usando as APIs de fachada.

Crie um outputDir gravável antes de executar exemplos que gravem nele. Amostras específicas de páginas exigem as páginas 2 ou 2 a 3. A extração recupera o conteúdo existente; a extração de texto não realiza OCR.

Os trechos são funções de exemplo independentes com suas inclusões do SDK e namespaces de exemplo. Configure o SDK do Aspose.PDF for C++ , forneça os recursos de entrada referenciados pelo exemplo e escolha caminhos de saída graváveis. Os exemplos mantêm os nomes dos campos de origem, índices de página, coordenadas e opções.

## Fluxos de trabalho do PdfExtractor

- [Verifique se PDF contém texto ou imagens](#check-if-pdf-contains-text-or-images)
- [Extrair anexos](#extract-attachments)
- [Extração de imagens — modo de extração de imagens](#extract-images-image-extraction-mode)
- [Extrair imagens de uma página específica](#extract-images-particular-page)
- [Extraia páginas do intervalo de imagens](#extract-images-range-pages)
- [Extraia imagens inteiras PDF streams](#extract-images-whole-pdf-streams)
- [Extrair imagens inteiras PDF](#extract-images-whole-pdf)
- [Modo de extração de texto](#extract-text-extraction-mode)
- [Extrair texto](#extract-text)

## Verificar se PDF contém texto ou imagens {#check-if-pdf-contains-text-or-images}

Iniciar a extração de texto e imagem e imprimir se o PDF contém algum tipo de conteúdo.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Preparar extração de texto com [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Verifique outra página de texto com [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Prepare a extração de imagem com [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Verifique outra imagem com [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Imprima os resultados ou mensagens de diagnóstico mostrados no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CheckIfPdfContainsTextOrImages(String inputFile)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractText();
		auto containsText = pdfExtractor->HasNextPageText();

		pdfExtractor->ExtractImage();

		auto containsImage = pdfExtractor->HasNextImage();

		String content = containsText ? (containsImage ? u"both text and image" : u"text only")
			: (containsImage ? u"image only" : u"neither text nor image");
		std::cout << "PDF contains " << content << std::endl;
	}
} // namespace  Facades::Examples::PDF_Extractor
```

## Extrair anexos {#extract-attachments}

Extraia anexos e grave-os em outputDir quando os nomes dos anexos estiverem presentes.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Prepare a extração de anexos com [PdfExtractor::ExtractAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractattachment/).
1. Leia nomes de anexos com [PdfExtractor::GetAttachNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachnames/).
1. Escreva anexos com [PdfExtractor::GetAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachment/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ExtractAttachments(String inputFile, String outputDir)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractAttachment();

		if (pdfExtractor->GetAttachNames()->get_Count() > 0)
		{
			pdfExtractor->GetAttachment(outputDir);
		}
	}
} // namespace  Facades::Examples::PDF_Extractor
```

## Modo de extração de imagens {#extract-images-image-extraction-mode}

Selecione o modo DefinedInResources e grave as imagens extraídas como arquivos PNG numerados.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada do PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina o modo de extração de imagem por meio de [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) usando os valores de exemplo.
1. Prepare a extração de imagem com [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Verifique outra imagem com [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Escreva cada imagem com [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/ExtractImageMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesImageExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractImageMode(ExtractImageMode::DefinedInResources);
    pdfExtractor->ExtractImage();

    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.png");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Png());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Extrair imagens de uma página específica {#extract-images-particular-page}

Extrair imagens da página 2 e gravar arquivos JPEG numerados.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina a página inicial através de [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) usando os valores de exemplo.
1. Defina a página final através de [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) usando os valores de exemplo.
1. Preparar extração de imagem com [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Verifique outra imagem com [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Escreva cada imagem com [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesParticularPage(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(2);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Extrair intervalo de páginas de imagens {#extract-images-range-pages}

Extraia imagens das páginas 2 a 3 e grave arquivos JPEG numerados.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina página inicial através de [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) usando os valores de exemplo.
1. Defina a página final através de [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) usando os valores de exemplo.
1. Prepare a extração de imagens com [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Verifique outra imagem com [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Escreva cada imagem com [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesRangePages(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(3);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Extrair imagens PDF completas {#extract-images-whole-pdf-streams}

Extraia imagens do PDF e grave cada JPEG por meio de um fluxo de arquivo.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Prepare a extração de imagens com [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Verifique outra imagem com [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Escreva cada imagem com [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDFStreams(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Extrair imagens inteiras PDF {#extract-images-whole-pdf}

Extraia imagens do PDF diretamente para caminhos JPEG numerados.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Prepare a extração de imagens com [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Verifique outra imagem com [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Escreva cada imagem com [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDF(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        ++index;
        pdfExtractor->GetNextImage((outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg"));
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Modo de extração de texto {#extract-text-extraction-mode}

Defina o modo de extração para o valor numérico 1 e escreva o texto de cada página extraída em um arquivo separado.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina o modo de extração de texto por meio de [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) usando os valores de exemplo.
1. Preparar extração de texto com [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Verifique se há outra página de texto com [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Escreva cada página de texto com [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractTextExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractTextMode(1);
    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText(
            (outputDir + u"/" + String(u"sample") + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Extrair texto {#extract-text}

Grave o texto da página extraída em arquivos de texto numerados.

1. Crie [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Prepare a extração de texto com [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Verifique outra página de texto com [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Escreva cada página de texto com [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractText(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText((outputDir + u"/" + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```
