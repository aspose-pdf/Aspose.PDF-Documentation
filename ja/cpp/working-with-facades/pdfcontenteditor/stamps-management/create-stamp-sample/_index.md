---
title: "C++ でサンプル画像スタンプを作成する"
linktitle: "サンプル画像スタンプを作成する"
type: docs
weight: 10
url: /ja/cpp/create-stamp-sample/
description: "Aspose.PDF 内の PdfContentEditor ファサードを使用して C++ でサンプル画像スタンプを作成する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor ファサードを使用してサンプル画像スタンプを作成する"
Abstract: "サンプル PNG 画像を書き込み、1ページの PDF を作成し、ID 1 の画像スタンプを適用する。"
---

このタスクには[PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持します。

## スタンプサンプルの作成

サンプルPNG画像を書き込み、1ページのPDFを作成して、IDが1の画像スタンプを適用します。

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成または開き、ページを以下の通りに準備します。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) を使用してスタンプ画像をバインドします。
1. 例示値を使用して、[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を通じてスタンプIDを設定してください。
1. 例示値を使用して、[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を通じてページ番号を設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定済みのスタンプを適用してください。
1. 結果として得られたPDF を [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して保存してください。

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
