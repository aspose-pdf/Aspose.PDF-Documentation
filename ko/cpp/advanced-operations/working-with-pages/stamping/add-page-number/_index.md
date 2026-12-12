---
title: "C++에서 PDF에 페이지 번호 추가"
linktitle: "페이지 번호 스탬프"
type: docs
weight: 120
url: /ko/cpp/add-page-number/
description: "PDF의 첫 번째 페이지에 페이지 번호 스탬프를 추가하거나, Aspose.PDF for C++를 사용하여 모든 페이지에 로마자 숫자 스탬프 사용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지를 10진수 또는 로마자 스탬프로 번호 매기기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF의 첫 번째 페이지에 페이지 번호 스탬프를 추가하는 방법 배우기. 두 번째 예제에서는 모든 페이지에 로마자 숫자 스탬프를 적용합니다."
---

Aspose.PDF for C++를 사용하여 PDF의 첫 번째 페이지에 페이지 번호 스탬프를 추가하거나 모든 페이지에 로마자 숫자 스탬프 사용

## 첫 번째 페이지에 번호 매기기

첫 페이지만 도장이 찍힙니다. 전체 페이지 수가 형식 문자열에 삽입됩니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/)를 생성하고, 현재 페이지를 나타내는 자리 표시자로 #를 사용하여 Format을 설정하세요.
1. 하단 여백, 정렬 방향 및 시작 번호(StartingNumber)를 1로 설정하세요.
1. 텍스트 상태를 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)에서 Arial로 구성하세요.
1. 1페이지에서 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_Format(String::Format(u"Page # of {0}", document->get_Pages()->get_Count()));
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(1);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    document->get_Pages()->idx_get(1)->AddStamp(pageNumberStamp);
    document->Save(outputFile);
}
```

## 모든 페이지에 로마자 숫자를 사용하여 페이지 번호를 매깁니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으로) 열기.
1. 시작 번호를 42로 설정한 [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/) 생성하기.
1. [NumberingStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/numberingstyle/)를 로마 숫자 대문자(NumeralsRomanUppercase)로 설정하기.
1. 정렬, 여백 및 텍스트 상태를 구성하세요.
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)에 대해 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStampRoman(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(42);
    pageNumberStamp->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    for (const auto& page : document->get_Pages()) {
        page->AddStamp(pageNumberStamp);
    }
    document->Save(outputFile);
}
```
