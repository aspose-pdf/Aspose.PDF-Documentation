---
title: "C++에서 PDF 페이지에 텍스트 및 이미지 추가"
linktitle: "PdfFileMend 클래스"
type: docs
weight: 90
url: /ko/cpp/pdffilemend-class/
description: "이미지와 서식이 적용된 텍스트를 PDF 페이지에 배치하고, Aspose.PDF for C++를 사용하여 합성 설정 또는 줄 바꿈을 구성합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PdfFileMend를 활용하여 PDF 텍스트 및 이미지 배치하기"
Abstract: "PdfFileMend를 사용하여 명시적인 좌표에 이미지와 서식이 적용된 텍스트를 배치합니다. 예제에는 합성 설정, 줄 바꿈, 여러 페이지에 텍스트 배치가 포함됩니다."
---

[PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)를 사용하여 PDF 페이지에 이미지와 서식이 적용된 텍스트를 배치하고, 합성 또는 단어 줄 바꿈을 구성합니다.

AddImage01에서 AddImage04까지, inputFile은 이미지 경로이며 해당 함수는 새로운 PDF 페이지를 생성합니다. 텍스트 예제는 PDF 경로를 받아들입니다. AddText03은 페이지 1과 3에 텍스트를 추가하기 전에 세 페이지를 추가로 덧붙입니다.

이 스니펫들은 SDK 포함 및 예제 네임스페이스가 포함된 독립적인 예제 함수입니다. Aspose.PDF for C++ SDK를 구성하고, 샘플에서 참조하는 입력 리소스를 제공한 후, 쓰기 가능한 출력 경로를 선택하세요. 예제는 소스 필드 이름, 페이지 인덱스, 좌표 및 옵션을 그대로 유지합니다.

## PdfFileMend 워크플로우

- [새 PDF에 이미지 추가](#add-an-image-to-a-new-pdf)
- [곱하기( Multiply ) 블렌딩 효과를 사용하여 이미지를 추가합니다.](#add-an-image-with-multiply-blending)
- [배타적 블렌딩(Exclusion blending) 및 플레이트 필터링(Flate filtering)이 적용된 이미지를 추가합니다.](#add-an-image-with-exclusion-blending-and-flate-filtering)
- [명시적인 합성 옵션이 포함된 이미지 추가](#add-an-image-with-explicit-compositing-options)
- [페이지에 서식이 적용된 텍스트 추가](#add-formatted-text-to-a-page)
- [서식이 적용된 텍스트에 단어 단위 줄 바꿈 설정](#set-word-wrapping-for-formatted-text)
- [여러 페이지에 텍스트 추가](#add-text-to-multiple-pages)

## 새 PDF에 이미지 추가 {#add-an-image-to-a-new-pdf}

새로운 한 페이지 PDF를 생성하고, 사각형 영역 (10, 650, 110, 750) 내에 inputFile을 이미지로 추가합니다.

1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 표시된 대로 페이지를 준비합니다.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 이미지를 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/)와 함께 배치합니다.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage01(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    mender->AddImage(inputFile, 1, 10, 650, 110, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 곱하기( Multiply ) 블렌딩 효과를 사용하여 이미지를 추가합니다 {#add-an-image-with-multiply-blending}

곱하기(Multiply) 합성 방식을 사용하여 새 페이지에 이미지를 배치합니다.

1. [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/)(을)를 사용하여 이미지 블렌딩 및 필터링을 설정하세요.
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 표시된 대로 페이지를 준비합니다.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 이미지를 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/)와 함께 배치합니다.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage02(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 배타적 블렌딩(Exclusion blending) 및 플레이트 필터링(Flate filtering)이 적용된 이미지를 추가합니다 {#add-an-image-with-exclusion-blending-and-flate-filtering}

배타적 블렌딩(Exclusion blending) 및 플레이트 필터링(Flate filtering)이 적용된 이미지를 새 페이지에 배치합니다.

1. [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/)(을)를 사용하여 이미지 블렌딩 및 필터링을 설정하세요.
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 표시된 대로 페이지를 준비합니다.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 이미지를 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/)와 함께 배치합니다.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Exclusion, ImageFilterType::Flate);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 명시적인 합성 옵션이 포함된 이미지 추가 {#add-an-image-with-explicit-compositing-options}

곱하기(Multiply) 블렌딩, 플레이트(Flate) 필터링을 적용하고 세 번째 합성 옵션을 false로 설정하여 이미지를 배치합니다.

1. [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/)(을)를 사용하여 이미지 블렌딩 및 필터링을 설정하세요.
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 표시된 대로 페이지를 준비합니다.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 이미지를 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/)와 함께 배치합니다.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage04(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply, ImageFilterType::Flate, false);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 페이지에 서식이 적용된 텍스트 추가 {#add-formatted-text-to-a-page}

1페이지에 "Aspose에 오신 것을 환영합니다!"를 좌표 (10, 750)에 추가합니다.

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)를 사용하여 텍스트 콘텐츠 및 서식을 생성하세요.
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/)를 사용하여 서식이 적용된 텍스트를 배치합니다.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText01(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 서식이 적용된 텍스트에 단어 단위 줄 바꿈 설정 {#set-word-wrapping-for-formatted-text}

페이지 1에 서식이 적용된 텍스트를 추가하고, 저장하기 전에 WrapMode를 ByWords로 설정.

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)를 사용하여 텍스트 콘텐츠 및 서식을 생성하세요.
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/)를 사용하여 서식이 적용된 텍스트를 배치합니다.
1. 예제 값들을 사용하여 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)를 통해 줄 바꿈 모드 설정.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Facades/WordWrapMode.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText02(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);
    mender->set_WrapMode(WordWrapMode::ByWords);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 여러 페이지에 텍스트 추가 {#add-text-to-multiple-pages}

입력 PDF에 세 페이지를 추가하고, 지정된 사각형 영역 내의 1페이지와 3페이지에 서식이 적용된 텍스트를 추가합니다.

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)를 사용하여 텍스트 콘텐츠 및 서식을 생성하세요.
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 생성하기.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 표시된 대로 페이지를 준비합니다.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/)를 사용하여 서식이 적용된 텍스트를 배치합니다.
1. PDF의 결과를 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->get_Pages()->Add();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    auto pageNums = MakeArray<int32_t>({1, 3});

    float llx = 10;
    float lly = 750;
    float urx = 310;
    float ury = 760;
    mender->AddText(message, pageNums, llx, lly, urx, ury);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```
