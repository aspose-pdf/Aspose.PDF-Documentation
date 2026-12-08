---
title: Criar uma Marca D'água de Imagem de Exemplo em C++
linktitle: Criar uma Marca D'água de Imagem de Exemplo
type: docs
weight: 10
url: /pt/cpp/create-stamp-sample/
description: Criar uma Marca D'água de Imagem de Exemplo em C++ com a faculdade PdfContentEditor em Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar uma Marca D'água de Imagem de Exemplo com a Faculdade PdfContentEditor
Abstract: Gravar uma imagem PNG de exemplo, criar um PDF de uma página e aplicar uma marca d'água de imagem com ID 1.
---

Usar [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e os passos da Referência da API.

## Criar amostra de carimbo

Gravar uma imagem PNG de exemplo, criar um PDF de uma página e aplicar uma marca d'água de imagem com ID 1.

1. Crie [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Crie ou abrir o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e preparar suas páginas conforme mostrado.
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule a imagem do carimbo com [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Defina o ID do carimbo por meio de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/), utilizando os valores de exemplo.
1. Defina número da página através de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando os valores de exemplo.
1. Defina posição da marca d'água com [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique a marca d'água configurada com [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Salve o PDF resultante com [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/bitmap.h>
#include <drawing/color.h>
#include <drawing/graphics.h>
#include <drawing/image.h>
#include <drawing/imaging/image_format.h>
#include <drawing/solid_brush.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateStampSample(String imageFile, String outputFile)
	{
		auto image = MakeObject<System::Drawing::Bitmap>(120, 60);
		auto graphics = System::Drawing::Graphics::FromImage(image);
		graphics->Clear(System::Drawing::Color::get_White());
		graphics->FillRectangle(MakeObject<System::Drawing::SolidBrush>(System::Drawing::Color::get_Blue()), 10, 10, 100,
			40);
		image->Save(imageFile, System::Drawing::Imaging::ImageFormat::get_Png());
		auto document = MakeObject<Aspose::Pdf::Document>();
		document->get_Pages()->Add();
		auto stamper = MakeObject<Aspose::Pdf::Facades::PdfFileStamp>();
		stamper->BindPdf(document);
		auto stamp = MakeObject<Aspose::Pdf::Facades::Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_StampId(1);
		stamp->set_PageNumber(1);
		stamp->SetOrigin(100, 400);
		stamper->AddStamp(stamp);
		stamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_ContentEditor
```
