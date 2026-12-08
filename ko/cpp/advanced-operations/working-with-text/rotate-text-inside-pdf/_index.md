---
title: "C++에서 PDF 텍스트 회전"
linktitle: "텍스트 회전"
type: docs
weight: 50
url: /ko/cpp/rotate-text-inside-pdf/
description: "C++에서 TextBuilder와 페이지 문단을 사용하여 개별 PDF 텍스트 조각과 전체 문단 회전하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 텍스트 조각 및 문단 회전 제어하기"
Abstract: "TextFragmentState와 TextParagraph를 사용하여 회전된 PDF 텍스트 생성하기. 위치가 지정된 조각, 개별적으로 회전된 문단 줄, 페이지 문단 흐름, 전체 다중행 문단 회전을 비교하기."
---

TextState를 통해 조각에 회전 적용 또는 전체 TextParagraph 회전하기. 이 예제는 회전된 텍스트로 구성된 새 문서를 생성하며, 입력 PDF의 기존 텍스트를 회전하지 않습니다.

## 시작하기 전에

Aspose.PDF for C++를 사용하여 C++ 프로젝트를 구성하고, 가능하면 라이선스를 적용합니다. 해당 스니펫은 제공된 예제에서 파생된 독립적인 함수들입니다: 예제 프로젝트의 헤더 및 네임스페이스 한정자가 제거되었으나, PDF 작업은 그대로 보존되었습니다. 각 함수와 함께 표시된 헤더를 포함하고, 애플리케이션에서 해당 함수를 호출합니다. 필요 시, 헬퍼 함수는 동일한 블록 내에 포함됩니다.

목적지 PDF 경로를 `outputFile`로 전달합니다. 대부분의 함수는 자체적으로 텍스트를 생성하며 `inputFile`를 사용하지 않습니다. 텍스트, 이미지 또는 글꼴을 읽는 예외적인 함수들은 아래에 설명되어 있습니다. 각 예제에서 지정된 글꼴이 존재하는지 확인하십시오.

여기서 사용되는 주요 API는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)입니다.

## 텍스트 조각 회전

### TextBuilder로 위치 설정된 조각 회전

서로 다른 수평 위치에 세 조각을 생성합니다. 첫 번째 조각은 회전하지 않고, 다음 두 조각은 각각 45도 및 90도로 회전시킨 후, 각각 TextBuilder로 추가합니다.

1. 페이지를 생성하고 세 개의 텍스트 조각 위치 및 글꼴을 설정하세요.
1. 첫 번째 조각은 회전하지 않고, 나머지 조각들의 회전 각도를 각각 45도 및 90도로 설정하세요.
1. 각 조각에 [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/)를 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### 개별 문단 줄을 회전합니다

(200, 600) 위치의 문단에 세 개의 조각을 추가합니다. 첫 번째 조각은 45도로 회전시키고, 세 번째 조각은 -45도로 회전시키며, 중간 조각은 회전하지 않습니다.

1. 페이지를 생성하고 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)를 (200, 600) 위치에 배치합니다.
1. 첫 번째 및 세 번째 조각을 각각 45도와 -45도로 회전시키고, 중간 조각은 회전하지 않습니다.
1. 세 조각을 줄 단위로 추가하고 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)로 문단을 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### 페이지 문단 흐름 내에서 조각을 회전합니다

페이지 문단에 세 조각을 직접 추가합니다. 첫 번째 조각은 회전하지 않고, 나머지 두 조각에는 각각 315도 및 270도 회전을 적용합니다.

1. [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 생성하고 세 개의 텍스트 조각에 스타일을 적용하세요.
1. 첫 번째 조각은 회전하지 않고, 나머지 조각의 회전 각도를 각각 315도 및 270도로 설정하세요.
1. 조각들을 페이지 문단에 직접 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## 전체 문단 회전

### 다중 행 문단 회전

포함된 rotatedLine 헬퍼를 사용하여 각 문단당 세 줄의 스타일링된 줄을 생성합니다. (200, 600) 위치에 45도, 135도, 225도, 315도로 회전된 네 개의 문단을 그립니다.

1. 페이지를 생성하고 `rotatedLine()`를 사용하여 스타일링된 텍스트 조각을 만드세요.
1. (200, 600) 위치에 각각 45도, 135도, 225도, 315도로 회전된 네 개의 문단을 생성하세요.
1. 각 문단에 세 줄을 추가하고, [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 문단을 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## 관련 텍스트 주제

- [텍스트 작업](/pdf/ko/cpp/working-with-text/)
- [C++에서 PDF에 텍스트 추가하기](/pdf/ko/cpp/add-text-to-pdf-file/)
- [C++에서 PDF 텍스트에 툴팁 추가](/pdf/ko/cpp/pdf-tooltip/)
- [C++에서 FloatingBox를 사용하여 PDF 레이아웃 구성](/pdf/ko/cpp/floating-box/)
- [C++ 로 PDF 의 텍스트를 교체](/pdf/ko/cpp/replace-text-in-pdf/)
- [C++에서 PDF 텍스트 검색 및 추출](/pdf/ko/cpp/search-and-get-text-from-pdf/)
- [형식 PDF 텍스트(C++)](/pdf/ko/cpp/text-formatting-inside-pdf/)

추가 유형 및 멤버는 [C++ API 참조용 Aspose.PDF](https://reference.aspose.com/pdf/cpp/)를 참조하십시오.
