---
title: Configure selos de imagem e texto PDF em C++
linktitle: Classe Stamp
type: docs
weight: 150
url: /pt/cpp/stamp-class/
description: Crie selos de imagem, selos PDF-page e de texto com posicionamento, rotação, transparência e seleção de página usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Configure e aplique objetos de selo PDF em C++
Abstract: Use a fachada Stamp com PdfFileStamp para aplicar imagens, páginas PDF e texto formatado. Os exemplos configuram origem, tamanho, rotação, posicionamento de fundo, opacidade e páginas de destino.
---

Use [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) para criar carimbos de imagem, página PDF e texto com posicionamento, rotação, transparência e seleção de página.

Esses exemplos usam Aspose::Pdf::Facades::Stamp. Forneça a imagem ou arquivo de carimbo PDF necessário; o exemplo de página PDF utiliza a página 1 da fonte do carimbo.

Os trechos são funções de exemplo independentes, com suas inclusões do SDK e namespaces de exemplo. Configure o SDK do Aspose.PDF for C++, forneça os recursos de entrada referenciados pelo exemplo e escolha caminhos de saída graváveis. Os exemplos mantêm os nomes dos campos de origem, índices de página, coordenadas e opções.

## Fluxos de trabalho de carimbos

- [Adicionar carimbo de imagem de fundo](#add-background-image-stamp)
- [Adicionar carimbo de imagem](#add-image-stamp)
- [Adicione a página do PDF como carimbo](#add-pdf-page-as-stamp)
- [Adicionar carimbo giratório ao PDF](#add-rotating-stamp-to-pdf)
- [Adicionar carimbo a páginas específicas](#add-stamp-to-specific-pages)
- [Adicionar carimbo de texto com estado de texto](#add-text-stamp-with-text-state)

## Adicionar carimbo de imagem de fundo {#add-background-image-stamp}

Aplicar uma estampa de imagem atrás do conteúdo da página com opacidade 0,35, rotação de 45 graus, tamanho de 160 por 80 e origem (200, 300).

1. Crie [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) e [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule a imagem do carimbo com [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. O conjunto é definido como plano de fundo através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina a opacidade por meio de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina a qualidade através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina rotação através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina as dimensões da estampa de imagem com [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Defina a posição do carimbo com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique o carimbo configurado com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## Adicionar carimbo de imagem {#add-image-stamp}

Aplicar uma estampa de imagem com ID 1 em (36, 520).

1. Crie [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) e [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule a imagem do carimbo com [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Defina o ID do carimbo através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina a posição da marca d’água com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique a carimbo configurado com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Adicionar página PDF como carimbo {#add-pdf-page-as-stamp}

Use a página 1 do stampPdf como carimbo na página 1 do PDF alvo em (36, 250).

1. Crie [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) e [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule a página de origem PDF com [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/).
1. Defina número da página através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina o posicionamento da marca d'água com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique a estampa configurada com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Adicionar carimbo giratório ao PDF {#add-rotating-stamp-to-pdf}

Insira uma imagem de 100 por 100 como carimbo na página 1, na metade da largura e da altura da página, e gire-a em 90 graus.

1. Crie [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) e [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) e [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Vincule a imagem do carimbo com [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Defina como plano de fundo através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina páginas através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina rotação por meio de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina a posição da estampa com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Leia a largura da página com [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Leia a altura da página com [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Defina as dimensões da marca d'água da imagem com [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Vincule a entrada do PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Aplique a carimbo configurado com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Adicionar carimbo a páginas específicas {#add-stamp-to-specific-pages}

Limite o carimbo de imagem à página 1, com tamanho 120 por 60 e origem (400, 40).

1. Crie [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) e [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule a imagem do carimbo com [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Defina páginas através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina a posição da estampa com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Defina as dimensões do carimbo de imagem com [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Aplique o carimbo configurado com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Adicionar carimbo de texto com estado de texto {#add-text-stamp-with-text-state}

Vincule o texto de aprovação formatado e um TextState a um carimbo e aplique-o em (36, 700) com rotação de 15 graus.

1. Crie o conteúdo e a formatação do texto com [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Configure a aparência do texto por meio de [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/).
1. Crie [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) e [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule o texto do carimbo formatado com [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/).
1. Defina o estilo do texto da estampa com [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/).
1. Defina a colocação da marca d'água com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Defina rotação por meio de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Aplique o carimbo configurado com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
