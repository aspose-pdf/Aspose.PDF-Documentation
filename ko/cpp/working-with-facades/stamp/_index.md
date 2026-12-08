---
title: "C++에서 PDF 이미지 및 텍스트 스탬프를 구성합니다."
linktitle: "스탬프 클래스"
type: docs
weight: 150
url: /ko/cpp/stamp-class/
description: "Aspose.PDF for C++를 사용하여 배치, 회전, 투명도 및 페이지 선택을 포함한 이미지, PDF-페이지 및 텍스트 스탬프를 생성합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 스탬프 객체를 구성하고 적용하기"
Abstract: "PdfFileStamp와 스탬프 페이사드를 사용하여 이미지, PDF 페이지 및 서식화된 텍스트를 적용합니다. 예제에서는 기준점, 크기, 회전, 배경 배치, 불투명도 및 대상 페이지를 구성합니다."
---

[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 배치, 회전, 투명도 및 페이지 선택을 포함한 이미지, PDF-페이지 및 텍스트 스탬프를 생성합니다.

다음 예제는 Aspose::Pdf::Facades::Stamp를 사용합니다. 필요한 이미지 또는 스탬프 PDF 파일을 제공하세요. PDF-페이지 샘플은 스탬프 소스의 1페이지를 사용합니다.

이 스니펫들은 SDK 포함 및 예제 네임스페이스가 포함된 독립적인 예제 함수입니다. Aspose.PDF for C++ SDK를 구성하고, 샘플에서 참조하는 입력 리소스를 제공한 후, 쓰기 가능한 출력 경로를 선택하세요. 예제는 소스 필드 이름, 페이지 인덱스, 좌표 및 옵션을 그대로 유지합니다.

## 스탬프 워크플로우

- [배경 이미지 스탬프 추가](#add-background-image-stamp)
- [이미지 스탬프 추가](#add-image-stamp)
- [PDF 페이지를 스탬프로 추가  ZXERAB00204XZ PDF에 회전 스탬프 추가](#add-pdf-page-as-stamp)
- [PDF에 회전 스탬프 추가](#add-rotating-stamp-to-pdf)
- [특정 페이지에 스탬프 추가](#add-stamp-to-specific-pages)
- [텍스트 상태가 포함된 텍스트 스탬프 추가](#add-text-stamp-with-text-state)

## 배경 이미지 스탬프 추가 {#add-background-image-stamp}

페이지 콘텐츠 뒤에 투명도 0.35, 회전 각도 45도, 크기 160x80, 기준점 (200, 300)으로 이미지 스탬프를 적용합니다.

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)와 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 스탬프 이미지를 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/)와 연결합니다.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 예제 값을 통해 배경으로 설정하세요.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 예제 값으로 불투명도를 설정하세요.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 예제 값으로 품질을 설정하세요.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 설정된 회전을 적용합니다. 예제 값을 사용하세요.
1. [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/)를 사용하여 이미지 스탬프의 크기를 설정하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 도장 배치를 설정하세요.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)를 사용하여 구성된 스탬프를 적용하세요.
1. PDF의 결과를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`를 사용하여 저장하세요.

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

## 이미지 스탬프 추가 {#add-image-stamp}

ID 1인 이미지 스탬프를 좌표 (36, 520)에 적용합니다.

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)와 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 스탬프 이미지를 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/)와 연결합니다.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 예제 값으로 스탬프 ID를 설정하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 도장 배치를 설정하세요.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)를 사용하여 구성된 스탬프를 적용하세요.
1. PDF의 결과를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`를 사용하여 저장하세요.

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

## PDF 페이지를 스탬프로 추가 {#add-pdf-page-as-stamp}

stampPdf의 1페이지를 대상 PDF의 1페이지 (36, 250) 위치에 스탬프로 사용합니다.

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)와 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 소스 PDF 페이지를 [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/)(으)로 바인딩합니다.
1. 예제 값에 따라 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 통해 페이지 번호를 설정하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 도장 배치를 설정하세요.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)를 사용하여 구성된 스탬프를 적용하세요.
1. PDF의 결과를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`를 사용하여 저장하세요.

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

## , PDF에 회전 스탬프를 추가합니다 {#add-rotating-stamp-to-pdf}

, 100×100 크기의 이미지 스탬프를 1페이지에 페이지 너비와 높이의 절반 위치에 배치하고 90도 회전합니다.

1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/), [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 및 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)를 생성하세요.
1. 스탬프 이미지를 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/)와 연결합니다.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 예제 값을 통해 배경으로 설정하세요.
1. 예제 값들을 사용하여 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 통해 페이지를 설정하세요.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 설정된 회전을 적용합니다. 예제 값을 사용하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 도장 배치를 설정하세요.
1. [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/)를 사용하여 페이지 폭을 읽으세요.
1. [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/)를 사용하여 페이지 높이를 읽으세요.
1. [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/)를 사용하여 이미지 스탬프의 크기를 설정하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)를 사용하여 구성된 스탬프를 적용하세요.
1. PDF의 결과를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`를 사용하여 저장하세요.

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

## 특정 페이지에 스탬프 추가 {#add-stamp-to-specific-pages}

이미지 스탬프를 1페이지로 제한하고 크기를 120×60, 시작점 좌표를 (400, 40)으로 설정합니다.

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)와 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 스탬프 이미지를 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/)와 연결합니다.
1. 예제 값들을 사용하여 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 통해 페이지를 설정하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 도장 배치를 설정하세요.
1. [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/)를 사용하여 이미지 스탬프의 크기를 설정하세요.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)를 사용하여 구성된 스탬프를 적용하세요.
1. PDF의 결과를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`를 사용하여 저장하세요.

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

## 텍스트 상태가 포함된 텍스트 스탬프 추가 {#add-text-stamp-with-text-state}

서식이 지정된 승인 텍스트와 TextState를 스탬프에 바인딩하여 (36, 700) 위치에 15도 회전하여 적용합니다.

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)를 사용하여 텍스트 콘텐츠 및 서식을 생성하세요.
1. [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 통해 텍스트 모양을 구성하세요.
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)와 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 서식이 적용된 도장 텍스트를 [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/)와 연결합니다.
1. [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/)를 사용하여 도장 텍스트 스타일을 설정하세요.
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/)를 사용하여 도장 배치를 설정하세요.
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)를 사용하여 설정된 회전을 적용합니다. 예제 값을 사용하세요.
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/)를 사용하여 구성된 스탬프를 적용하세요.
1. PDF의 결과를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`를 사용하여 저장하세요.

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
