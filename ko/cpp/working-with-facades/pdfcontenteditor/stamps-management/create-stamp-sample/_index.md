---
title: "C++에서 샘플 이미지 스탬프 생성하기"
linktitle: "샘플 이미지 스탬프 생성하기"
type: docs
weight: 10
url: /ko/cpp/create-stamp-sample/
description: "Aspose.PDF의 PdfContentEditor 페이сер드를 사용하여 C++에서 샘플 이미지 스탬프 생성하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이сер드를 사용하여 샘플 이미지 스탬프 생성하기"
Abstract: "샘플 PNG 이미지 작성, 1페이지 PDF 생성, ID 1로 이미지 스탬프 적용하기."
---

이 작업에 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 스탬프 샘플 생성하기

샘플 PNG 이미지를 작성하고, 1페이지짜리 PDF를 생성한 후, ID가 1인 이미지 스탬프를 적용합니다.

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)를 생성하세요.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 페이지를 예시와 같이 준비합니다.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. 스탬프 이미지를 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/)에 바인딩합니다.
1. 예시 값들을 사용하여 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 통해 스탬프 ID를 설정하세요.
1. 예시 값들을 사용하여 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 통해 페이지 번호를 설정하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 스탬프 배치를 설정하세요.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)로 구성된 스탬프를 적용하세요.
1. 결과물인 PDF를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`로 저장하세요.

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
