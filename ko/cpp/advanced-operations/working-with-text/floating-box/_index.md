---
title: "C++에서 PDF 레이아웃에 FloatingBox 사용하기"
linktitle: "FloatingBox 사용하기"
type: docs
weight: 30
url: /ko/cpp/floating-box/
description: "C++을 사용해 PDF 문서에 테두리, 열, 배경색, 오프셋, 정렬이 설정된 FloatingBox 컨테이너 생성하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++으로 부유 텍스트 컨테이너 및 열 레이아웃 구축하기"
Abstract: "Aspose.PDF for C++를 사용해 텍스트를 FloatingBox 컨테이너 내에 배치하고, 테두리, 열 너비 및 간격, 배경색, 절대 위치 지정, 수평 및 수직 정렬을 구성합니다."
---

FloatingBox는 구성 가능한 컨테이너 내에 단락들을 그룹화합니다. 테두리가 있는 텍스트 블록, 열 레이아웃, 배경 및 위치 지정된 페이지 콘텐츠에 사용하세요. 아래의 각 예제는 새로운 PDF 문서를 생성합니다.

## 시작하기 전에

Aspose.PDF for C++를 사용하여 C++ 프로젝트를 구성하고, 가능하면 라이선스를 적용합니다. 해당 스니펫은 제공된 예제에서 파생된 독립적인 함수들입니다: 예제 프로젝트의 헤더 및 네임스페이스 한정자가 제거되었으나, PDF 작업은 그대로 보존되었습니다. 각 함수와 함께 표시된 헤더를 포함하고, 애플리케이션에서 해당 함수를 호출합니다. 필요 시, 헬퍼 함수는 동일한 블록 내에 포함됩니다.

목적지 PDF 경로를 `outputFile`로 전달합니다. 대부분의 함수는 자체적으로 텍스트를 생성하며 `inputFile`를 사용하지 않습니다. 텍스트, 이미지 또는 글꼴을 읽는 예외적인 함수들은 아래에 설명되어 있습니다. 각 예제에서 지정된 글꼴이 존재하는지 확인하십시오.

여기서 사용되는 주요 API는 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)입니다.

## 기본 FloatingBox 사용법

### 테두리가 있는 텍스트 컨테이너 생성

검은색 테두리가 있는 400x30 포인트 크기의 FloatingBox를 생성하고 반복 기능을 비활성화한 후, 상자를 페이지 단락에 추가하기 전에 텍스트 조각을 추가합니다.

1. 페이지 및 검은색 테두리가 있는 400x30 포인트 크기의 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)를 생성하세요.
1. 상자 반복 기능을 비활성화하고 상자에 텍스트 조각을 추가한 후, 상자를 페이지 단락에 추가합니다.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## 다중 열 지원

### 텍스트를 세 줄로 배치

페이지 너비, 여백 및 10포인트 간격을 기반으로 열 너비를 계산합니다. 반복되는 FloatingBox에 세 개의 열을 구성하고, 제공된 문단을 열 개 복사하여 추가합니다.

1. 페이지를 생성하고, 페이지 너비, 여백 및 10포인트 간격을 기반으로 열 너비를 계산하세요.
1. [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)를 세 개의 열과 계산된 너비 및 간격으로 반복 구성하세요.
1. 문단 열 개를 박스에 추가하고, 박스를 페이지에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 열의 각 문단을 시작합니다

동일한 세 개의 열 구성과 동일하게 설정하고, 각 추가된 조각에 대해 IsFirstParagraphInColumn을 true로 설정하여 열의 시작을 강제합니다.

1. 페이지를 생성하고 10포인트 간격으로 구분된 세 열로 구성된 반복형 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)를 구성하세요.
1. 박스에 추가하기 전에 각 프래그먼트에 [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)를 활성화합니다.
1. 박스를 페이지 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## 배경 및 위치 지정

### 배경색 설정

배경색을 설정하고 반복이 비활성화된 크기 400×30포인트 박스를 생성합니다.

1. 페이지와 배경색이 연한 녹색인 크기 400×30포인트 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)를 생성하세요.
1. 반복을 비활성화하고, 상자에 텍스트를 추가한 후, 해당 상자를 페이지 문단에 추가합니다.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 상자의 위치를 오프셋으로 조정합니다

상단을 45, 왼쪽을 15로 설정하고, 절대 위치 지정을 선택한 후, 두 개의 일반 텍스트 조각 사이에 테두리가 있는 박스를 추가합니다.

1. 테두리가 있는 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)을 생성하고, 텍스트 조각을 추가하세요.
1. `Top`을 45로, `Left`을 15로, 위치 지정 모드를 `Absolute`로 설정하세요.
1. 페이지 문단 내 두 텍스트 조각 사이에 박스를 삽입합니다.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### 플로팅 컨테이너 정렬

우측에 정렬된 100x100포인트 테두리 박스 세 개를 생성합니다. 하단, 중앙, 상단 수직 정렬을 비교합니다.

1. [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 및 텍스트가 있는 100x100포인트 테두리 박스 세 개를 생성하세요.
1. 박스들을 우측 정렬하고 수직 정렬을 각각 하단, 중앙, 상단으로 설정합니다.
1. 페이지 문단에 세 상자 모두를 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## 관련 텍스트 주제

- [텍스트 작업](/pdf/ko/cpp/working-with-text/)
- [C++에서 PDF에 텍스트 추가하기](/pdf/ko/cpp/add-text-to-pdf-file/)
- [C++에서 PDF 텍스트에 툴팁 추가](/pdf/ko/cpp/pdf-tooltip/)
- [C++ 로 PDF 의 텍스트를 교체](/pdf/ko/cpp/replace-text-in-pdf/)
- [C++ 내의 PDF 텍스트 회전](/pdf/ko/cpp/rotate-text-inside-pdf/)
- [C++에서 PDF 텍스트 검색 및 추출](/pdf/ko/cpp/search-and-get-text-from-pdf/)
- [형식 PDF 텍스트(C++)](/pdf/ko/cpp/text-formatting-inside-pdf/)

추가 유형 및 멤버는 [C++ API 참조용 Aspose.PDF](https://reference.aspose.com/pdf/cpp/)를 참조하십시오.
