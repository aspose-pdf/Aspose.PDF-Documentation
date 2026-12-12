---
title: "C++를 사용하여 PDF에 텍스트 추가"
linktitle: "텍스트 추가"
type: docs
weight: 10
url: /ko/cpp/add-text-to-pdf-file/
description: "C++를 사용하여 PDF 문서에 텍스트, 단락, 하이퍼링크, LaTeX 조각을 추가하고 사용자 정의 글꼴을 로드합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ 예제를 사용하여 PDF 텍스트 삽입 및 스타일 지정"
Abstract: "TextFragment, TextParagraph 및 TextBuilder를 사용하여 PDF 텍스트 생성. 예제에는 글꼴 스타일링, 투명도, 그라데이션, LaTeX 콘텐츠, 하이퍼링크 및 사용자 정의 글꼴이 포함됩니다."
---

Aspose.PDF for C++를 사용하여 텍스트 조각을 생성하여 페이지 단락에 추가하거나 TextBuilder로 배치합니다. 본 페이지의 예제는 새 문서를 생성하며, 입력 PDF 파일에 텍스트를 추가하지는 않습니다.

## 시작하기 전에

Aspose.PDF for C++를 사용하여 C++ 프로젝트를 구성하고, 가능하면 라이선스를 적용합니다. 해당 스니펫은 제공된 예제에서 파생된 독립적인 함수들입니다: 예제 프로젝트의 헤더 및 네임스페이스 한정자가 제거되었으나, PDF 작업은 그대로 보존되었습니다. 각 함수와 함께 표시된 헤더를 포함하고, 애플리케이션에서 해당 함수를 호출합니다. 필요 시, 헬퍼 함수는 동일한 블록 내에 포함됩니다.

목적지 PDF 경로를 `outputFile`로 전달합니다. 대부분의 함수는 자체적으로 텍스트를 생성하며 `inputFile`를 사용하지 않습니다. 텍스트, 이미지 또는 글꼴을 읽는 예외적인 함수들은 아래에 설명되어 있습니다. 각 예제에서 지정된 글꼴이 존재하는지 확인하십시오.

여기서 사용하는 주요 API는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/), [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/), [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/), [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/), [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/)입니다.

## 기본 텍스트 삽입

### 텍스트 조각 추가

페이지를 생성하고 TextFragment를 좌표 (100, 600)에 배치한 뒤, 페이지의 문단에 추가하고 PDF를 저장합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 생성하고 그 위치를 (100, 600)으로 설정하세요.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
    textFragment->set_Position(MakeObject<Position>(100, 600));

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### 문단을 추가합니다

입력 디렉터리에서 lorem.txt을(를) 읽어들이거나, 누락된 경우 대체 텍스트를 사용합니다. 텍스트 빌더를 사용하여 문단을 추가하기 전에 첫 줄 들여쓰기를 20포인트로 설정하고, 문단 사각형 및 자동 하이픈 처리를 설정합니다.

1. 한 페이지를 갖는 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 `lorem.txt`를 읽어들이거나, 대체 텍스트를 사용하세요.
1. 문단 사각형, 첫 줄 20포인트 들여쓰기, 자동 하이픈 처리를 설정하세요.
1. 스타일이 적용된 텍스트를 한 줄로 추가하고, [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 문단을 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddParagraph(String inputFile, String outputFile)
{
    auto loremPath = System::IO::Path::Combine(inputFile, u"lorem.txt");

    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                          : String(u"Lorem ipsum sample text not found.");

        auto builder = MakeObject<TextBuilder>(page);
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_FirstLineIndent(20);
        paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 800, 400, 200, true));
        paragraph->get_FormattingOptions()->set_WrapMode(
            TextFormattingOptions::WordWrapMode::DiscretionaryHyphenation);

        auto fragment = MakeObject<TextFragment>(text);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);

        paragraph->AppendLine(fragment);
        builder->AppendParagraph(paragraph);

        document->Save(outputFile);
    }
}
```

### 문단 들여쓰기 설정

inputFile로 제공된 텍스트 파일을 읽어들이며, 파일이 존재하지 않을 경우 대체 텍스트를 사용합니다. 두 개의 별도 문단 사각형을 사용하여 첫 줄 20포인트 들여쓰기와 그 후 줄 20포인트 들여쓰기를 비교합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 페이지 하나로 생성하고 입력 텍스트를 로드하거나 대체 텍스트를 사용하세요.
1. 별도의 사각형 안에 두 개의 문단을 생성하고, 각각에 동일한 스타일이 적용된 텍스트를 추가하세요.
1. 첫 번째 문단에는 20포인트 첫 줄 들여쓰기를, 두 번째 문단에는 20포인트 후속 줄 들여쓰기를 설정한 후, [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)로 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddParagraphsIndents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    String text = System::IO::File::Exists(inputFile) ? System::IO::File::ReadAllText(inputFile)
        : String(u"Lorem ipsum sample text not found.");

    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_FontSize(12);

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph1 = MakeObject<TextParagraph>();
    paragraph1->set_FirstLineIndent(20);
    paragraph1->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 800, 300, 50, true));
    paragraph1->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);
    paragraph1->AppendLine(fragment);
    builder->AppendParagraph(paragraph1);

    auto paragraph2 = MakeObject<TextParagraph>();
    paragraph2->set_SubsequentLinesIndent(20);
    paragraph2->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(320, 800, 500, 50, true));
    paragraph2->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);
    paragraph2->AppendLine(fragment);
    builder->AppendParagraph(paragraph2);

    document->Save(outputFile);
}
```

### 줄 바꿈 삽입

TextFragment 내에 줄 바꿈을 포함시키고, 이를 (100, 600) 위치의 TextParagraph에 추가한 후 TextBuilder로 렌더링합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 페이지 하나로 생성하고, 분할 텍스트에 줄 바꿈을 추가하세요.
1. 분할 텍스트를 스타일링한 뒤, (100, 600) 위치의 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)에 추가합니다.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)(을)를 사용하여 페이지에 단락을 추가하세요.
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

void AddNewLine(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment =
        MakeObject<TextFragment>(String(u"Applicant Name: ") + String(u"\n") + String(u" Joe Smoe"));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());

    auto paragraph = MakeObject<TextParagraph>();
    paragraph->AppendLine(textFragment);
    paragraph->set_Position(MakeObject<Position>(100, 600));

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### 레이아웃 알림을 검사합니다

알림 로깅 활성화, 네 개의 명시적 줄 바꿈이 포함된 텍스트 조각 추가 및 PDF 저장 전 첫 번째 페이지 알림 인쇄.

1. 새 문서에서 알림 로깅 활성화 및 페이지 추가.
1. 명시적 줄 바꿈을 포함하는 네 개의 조각을 페이지段落에 추가.
1. 페이지 1에 대해 [GetNotifications()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getnotifications/) 호출 및 결과 인쇄.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void DetermineLineBreak(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_EnableNotificationLogging(true);

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 4; i++)
    {
        auto text = MakeObject<TextFragment>(
            String(u"Lorem ipsum \r\ndolor sit amet, consectetur adipiscing elit, ") +
            String(u"sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. ") +
            String(u"Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris ") +
            String(u"nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in ") +
            String(u"reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla ") +
            String(u"pariatur. Excepteur sint occaecat cupidatat non proident, sunt in ") +
            String(u"culpa qui officia deserunt mollit anim id est laborum."));
        text->get_TextState()->set_FontSize(20);
        page->get_Paragraphs()->Add(text);
    }

    std::cout << (document->get_Pages()->idx_get(1)->GetNotifications()) << std::endl;
    document->Save(outputFile);
}
```

### 텍스트 너비 측정

字符 A부터 z까지 14포인트 크기에서 Font::MeasureString과 TextState::MeasureString을 비교. 이 진단은 측정값이 기대값과 다를 경우에만 메시지를 기록하며, PDF를 생성하지 않으며 파일 매개변수도 사용하지 않습니다. 고정된 기대 너비는 시스템에 설치된 Arial 폰트에 의존합니다.

1. Arial 글꼴을 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)로 찾아 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 14포인트로 설정합니다.
1. [Font::MeasureString()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/measurestring/) 및 `TextState::MeasureString()`를 사용해 A부터 z까지의 글자 크기를 측정합니다.
1. 측정 결과를 예시 검사와 비교하고 차이점을 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <cmath>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetTextWidthDynamically(String inputFile, String outputFile)
{
    auto font = FontRepository::FindFont(String(u"Arial"));
    auto textState = MakeObject<TextState>();
    textState->set_Font(font);
    textState->set_FontSize(14);

    if (std::abs(font->MeasureString(String(u"A"), 14) - 9.337) > 0.001)
    {
        std::cout << (String(u"Unexpected font string measure!")) << std::endl;
    }

    if (std::abs(textState->MeasureString(String(u"z")) - 7.0) > 0.001)
    {
        std::cout << (String(u"Unexpected font string measure!")) << std::endl;
    }

    for (char16_t c = u'A'; c <= u'z'; c++)
    {
        double fontMeasure = font->MeasureString(String(c, 1), 14);
        double textStateMeasure = textState->MeasureString(String(c, 1));
        if (std::abs(fontMeasure - textStateMeasure) > 0.001)
        {
            std::cout << (String(u"Font and state string measuring doesn't match!")) << std::endl;
        }
    }
}
```

### 텍스트 하이퍼링크를 추가합니다

여러 TextSegment 객체로부터 프래그먼트를 구성하고, 'Aspose로 링크' 라벨이 붙은 세그먼트에만 WebHyperlink를 할당합니다. 해당 세그먼트를 파란색 기울임꼴로 서식화합니다.

1. 한 페이지를 가진 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, 여러 [TextSegment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsegment/) 객체로부터 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 구성하세요.
1. 'Aspose로 링크' 세그먼트에 [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/)를 할당하고 파란색 기울임꼴로 서식화합니다.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextWithHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text Fragment"));
    fragment->get_Segments()->Add(MakeObject<TextSegment>(String(u" ... Text Segment 1...")));

    auto segment = MakeObject<TextSegment>(String(u"Link to Aspose"));
    fragment->get_Segments()->Add(segment);
    segment->set_Hyperlink(MakeObject<WebHyperlink>(String(u"https://products.aspose.com/pdf")));
    segment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    segment->get_TextState()->set_FontStyle(FontStyles::Italic);

    fragment->get_Segments()->Add(MakeObject<TextSegment>(String(u"TextSegment without hyperlink")));

    page->get_Paragraphs()->Add(fragment);
    document->Save(outputFile);
}
```

### 오른쪽 정렬 아랍어 텍스트 추가

공급된 유니코드 아랍어 문자열을 타호마(Tahoma), 14포인트로 추가하고 조각을 오른쪽 정렬합니다. 필요한 아랍어 글리프를 포함한 폰트를 사용합니다.

1. 아랍어 텍스트를 포함하는 조각이 하나 있는 단일 페이지로 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을(를) 생성하세요.
1. 글꼴을 Tahoma, 크기를 14포인트로 설정하고, 가로 정렬을 `Right`로 설정하세요.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextWithRtlText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(
        String(u"\u064a\u0639\u062a\u0628\u0631 \u062e\u0648\u062c\u0627 \u0646\u0635\u0631 "
               u"\u0627\u0644\u062f\u064a\u0646 \u0634\u062e\u0635\u064a\u0629 "
               u"\u0641\u0648\u0644\u0643\u0644\u0648\u0631\u064a\u0629 \u0645\u0646 "
               u"\u0627\u0644\u0634\u0631\u0642 \u0627\u0644\u0625\u0633\u0644\u0627\u0645\u064a "
               u"\u0648\u0628\u0639\u0636 \u0634\u0639\u0648\u0628 \u0627\u0644\u0628\u062d\u0631 "
               u"\u0627\u0644\u0623\u0628\u064a\u0636 \u0627\u0644\u0645\u062a\u0648\u0633\u0637 "
               u"\u200b\u200b\u0648\u0627\u0644\u0628\u0644\u0642\u0627\u0646\u060c \u0648\u0647\u0648 "
               u"\u0628\u0637\u0644 \u0627\u0644\u0642\u0635\u0635 "
               u"\u0648\u0627\u0644\u062d\u0643\u0627\u064a\u0627\u062a "
               u"\u0627\u0644\u0642\u0635\u064a\u0631\u0629 \u0627\u0644\u0641\u0643\u0627\u0647\u064a\u0629 "
               u"\u0648\u0627\u0644\u0633\u0627\u062e\u0631\u0629\u060c "
               u"\u0648\u0623\u062d\u064a\u0627\u0646\u064b\u0627 "
               u"\u0627\u0644\u062d\u0643\u0627\u064a\u0627\u062a \u0627\u0644\u064a\u0648\u0645\u064a\u0629."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Tahoma")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    textFragment->set_HorizontalAlignment(HorizontalAlignment::Right);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## 텍스트 서식

### 프래그먼트 및 세그먼트 서식 설정

인사말에 굵게, 기울임, 밑줄, 크기 및 색상 설정을 적용하세요. 포함된 addSegment 헬퍼를 사용하여 개별적으로 서식이 적용된 첨자 세그먼트를 포함한 두 번째 프래그먼트를 생성하세요.

1. [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 생성하고 인사 메시지 조각의 글꼴, 크기, 색상 및 스타일을 설정하세요.
1. `addSegment()`를 사용하여 개별적으로 서식이 지정된 아랫첨자 세그먼트로 구성된 두 번째 조각을 조립합니다.
1. 두 프래그먼트 모두를 페이지 문단에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static void addSegment(SharedPtr<TextFragment> formula, String text, SharedPtr<TextState> state,
                       SharedPtr<Position> position)
{
    auto segment = MakeObject<TextSegment>(text);
    segment->set_TextState(state);
    segment->set_Position(position);
    formula->get_Segments()->Add(segment);
}

void AddTextWithFontStyling(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto formula = MakeObject<TextFragment>();
    auto textFragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    textFragment->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textFragment->get_TextState()->set_Underline(true);
    textFragment->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto textStateLetters = MakeObject<TextState>();
    textStateLetters->set_Font(FontRepository::FindFont(String(u"Arial")));
    textStateLetters->set_FontSize(14);
    textStateLetters->set_ForegroundColor(Color::get_Blue());
    textStateLetters->set_FontStyle(FontStyles::Bold);

    auto textStateIndex = MakeObject<TextState>();
    textStateIndex->set_Font(FontRepository::FindFont(String(u"Arial")));
    textStateIndex->set_FontSize(14);
    textStateIndex->set_ForegroundColor(Color::get_DarkRed());
    textStateIndex->set_Subscript(true);

    auto position = MakeObject<Position>(100, 500);
    addSegment(formula, String(u"S = a"), textStateLetters, position);
    addSegment(formula, String(u"2n"), textStateIndex, position);
    addSegment(formula, String(u" + a"), textStateLetters, position);
    addSegment(formula, String(u"2n+1"), textStateIndex, position);
    addSegment(formula, String(u" + a"), textStateLetters, position);
    addSegment(formula, String(u"2n+2"), textStateIndex, position);
    formula->set_HorizontalAlignment(HorizontalAlignment::Left);

    page->get_Paragraphs()->Add(textFragment);
    page->get_Paragraphs()->Add(formula);
    document->Save(outputFile);
}
```

### 텍스트에 밑줄 적용

Arial 폰트 텍스트 조각에 밑줄을 적용하고 위치를 (10, 800)으로 설정한 후 TextBuilder로 추가합니다.

1. 하나의 페이지와 Arial 폰트 텍스트 조각을 포함하는 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. 조각의 텍스트 상태에서 [Underline](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_underline/)를 활성화하고 조각의 위치를 (10, 800)으로 설정합니다.
1. [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/)를 추가하세요.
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

void AddUnderlineText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto textBuilder = MakeObject<TextBuilder>(page);

    auto fragment = MakeObject<TextFragment>(String(u"Hello, ASPOSE.PDF!"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(10);
    fragment->get_TextState()->set_Underline(true);
    fragment->set_Position(MakeObject<Position>(10, 800));
    textBuilder->AppendText(fragment);

    document->Save(outputFile);
}
```

### 투명 텍스트 추가

부분적으로 투명한 채워진 직사각형을 그려서 Color::FromArgb를 사용해 알파 값이 30인 녹색 텍스트를 추가합니다.

1. 페이지를 생성하고 부분적으로 투명한 채워진 직사각형이 포함된 그래프를 추가하세요.
1. 텍스트 프래그먼트를 생성하고 [Color::FromArgb()](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/fromargb/)를 사용해 전경을 알파 값이 30인 녹색으로 설정하세요.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextTransparent(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto canvas = MakeObject<Aspose::Pdf::Drawing::Graph>(100.0, 400.0);
    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 400, 400);
    rectangle->get_GraphInfo()->set_FillColor(Color::FromArgb(128, 0xC5, 0xB5, 0xFF));
    canvas->get_Shapes()->Add(rectangle);
    canvas->set_IsChangePosition(false);
    page->get_Paragraphs()->Add(canvas);

    auto text = MakeObject<TextFragment>(String(
        u"This is the transparent text. This is the transparent text. This is the transparent text."));
    text->get_TextState()->set_ForegroundColor(Color::FromArgb(30, 0, 255, 0));
    page->get_Paragraphs()->Add(text);

    document->Save(outputFile);
}
```

### 보이지 않는 텍스트를 추가합니다

동일한 페이지에 가시적이고 보이지 않는 프래그먼트를 추가합니다. 두 번째 프래그먼트는 Invisible이 활성화되어 있으며, 해당 텍스트는 여전히 PDF 콘텐츠이며 텍스트 추출을 통해 확인할 수 있습니다.

1. 페이지를 생성하고 해당 문단에 보이는 프래그먼트를 추가하세요.
1. 두 번째 프래그먼트의 텍스트 상태에 [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)를 설정하고, 해당 프래그먼트를 동일한 페이지에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextInvisible(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text1 = MakeObject<TextFragment>(
        String(u"This is the visible text. This is the visible text. This is the visible text."));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(
        String(u"This is the invisible text. This is the invisible text. This is the invisible text."));
    text2->get_TextState()->set_Invisible(true);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### 텍스트 테두리 그리기

프래그먼트의 배경, 전경, 그리고 스트로킹 색상을 설정한 후, DrawTextRectangleBorder를 활성화하여 해당 텍스트 영역의 외곽선을 그립니다.

1. 새 페이지에 텍스트 프래그먼트를 생성하고 배치합니다.
1. 해당 프래그먼트의 배경, 전경, 그리고 스트로킹 색상을 설정한 후, [DrawTextRectangleBorder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)를 활성화하세요.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 프래그먼트를 추가하세요.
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

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextBorder(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is sample text with border."));
    textFragment->set_Position(MakeObject<Position>(10, 700));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
    textFragment->get_TextState()->set_StrokingColor(Color::get_DarkRed());
    textFragment->get_TextState()->set_DrawTextRectangleBorder(true);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendText(textFragment);

    document->Save(outputFile);
}
```

### 텍스트 취소선 적용

밝은 회색 배경과 빨간색 글자색을 가진 굵은 텍스트 조각에 취소선을 활성화한 후 TextBuilder로 배치합니다.

1. 밝은 회색 배경과 붉은 색상의 전경을 가진 굵은 텍스트 조각을 생성하세요.
1. [StrikeOut](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)를 활성화하고 조각의 위치를 설정합니다.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 새 페이지에 조각을 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddStrikeoutText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is sample strikeout text."));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
    textFragment->get_TextState()->set_StrikeOut(true);
    textFragment->get_TextState()->set_FontStyle(FontStyles::Bold);
    textFragment->set_Position(MakeObject<Position>(100, 600));

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendText(textFragment);

    document->Save(outputFile);
}
```

## 고급 색상 효과

### 축 방향 그라데이션 적용

36포인트 제목의 전경 색상에 빨간색에서 파란색으로 변하는 GradientAxialShading 패턴을 지정합니다.

1. 새 페이지에 36포트 제목을 생성하고 배치합니다.
1. 전경색의 패턴 색상 공간을 적색에서 청색으로 이루어진 [GradientAxialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientaxialshading/)로 설정하고 밑줄을 활성화하세요.
1. 페이지 단락에 제목을 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientAxialShading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Drawing;

void ApplyGradientAxialShadingToText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"PDF TITLE"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_FontSize(36);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial Bold")));
    textFragment->get_TextState()->set_ForegroundColor(MakeObject<Color>());
    textFragment->get_TextState()->get_ForegroundColor()->set_PatternColorSpace(
        MakeObject<GradientAxialShading>(Color::get_Red(), Color::get_Blue()));
    textFragment->get_TextState()->set_Underline(true);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### 원형 그라데이션을 적용합니다

36포트 제목의 전경색에 적색에서 청색으로 이루어진 GradientRadialShading 패턴을 할당합니다.

1. 새 페이지에 36포트 제목을 생성하고 배치합니다.
1. 전경색의 패턴 색상 공간을 적색에서 청색으로 이루어진 [GradientRadialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientradialshading/)로 설정하고 밑줄을 활성화하세요.
1. 페이지 단락에 제목을 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientRadialShading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Drawing;

void ApplyGradientRadialShadingToText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"PDF TITLE"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_FontSize(36);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial Bold")));
    textFragment->get_TextState()->set_ForegroundColor(MakeObject<Color>());
    textFragment->get_TextState()->get_ForegroundColor()->set_PatternColorSpace(
        MakeObject<GradientRadialShading>(Color::get_Red(), Color::get_Blue()));
    textFragment->get_TextState()->set_Underline(true);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## LaTeX 조각

### LaTeX 수식 추가

중괄호, 주석 및 수식이 포함된 TeXFragment를 페이지 문단에 추가합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. LaTeX 수식을 포함하는 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)를 생성하여 페이지 문단에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextLatexFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TeXFragment>(String(
        u"\\underbrace{\\overbrace{a+b}^6 \\cdot \\overbrace{c+d}^7}_\\text{example of text} = 42"));
    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## 사용자 정의 글꼴

### 파일에서 글꼴 로드

폰트 파일 경로를 inputFile로 전달합니다. FontRepository::OpenFont로 열고, 파란색 24포트 이탤릭체 인사말에 사용합니다.

1. 입력 폰트 파일을 [FontRepository::OpenFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/openfont/)로 여세요.
1. 페이지를 생성하고, 열린 폰트를 위치 지정된, 파란색, 24포트 이탤릭체 단편에 설정하세요.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UseCustomFontFromFile(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();

	auto fragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
	fragment->set_Position(MakeObject<Position>(100, 600));
	fragment->get_TextState()->set_Font(FontRepository::OpenFont(inputFile));
	fragment->get_TextState()->set_FontSize(24);
	fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
	fragment->get_TextState()->set_FontStyle(FontStyles::Italic);

	page->get_Paragraphs()->Add(fragment);
	document->Save(outputFile);
}
```

### 스트림에서 폰트 로드하기

OpenType 폰트 경로를 inputFile로 전달합니다. FontTypes::OTF를 사용하여 폰트 스트림을 FontRepository::OpenFont로 열고, 임베딩을 활성화한 후, 새로운 PDF에서 폰트를 사용합니다.

1. 입력 폰트를 스트림으로 열고, [FontTypes::OTF](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fonttypes/)를 통해 [FontRepository::OpenFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/openfont/)에 전달하세요.
1. 글꼴 임베딩을 활성화하고, 위치가 지정된 텍스트 조각에 해당 글꼴을 적용합니다.
1. 조각을 새 페이지에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UseCustomFontFromStream(String inputFile, String outputFile)
{

	auto fontStream = System::IO::File::OpenRead(inputFile);
	auto font = FontRepository::OpenFont(fontStream, FontTypes::OTF);
	font->set_IsEmbedded(true);

	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();

	auto fragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
	fragment->set_Position(MakeObject<Position>(100, 600));
	fragment->get_TextState()->set_Font(font);
	fragment->get_TextState()->set_FontSize(14);
	fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
	fragment->get_TextState()->set_FontStyle(FontStyles::Italic);

	page->get_Paragraphs()->Add(fragment);
	document->Save(outputFile);

}
```

## 관련 텍스트 주제

- [텍스트 작업](/pdf/ko/cpp/working-with-text/)
- [C++에서 PDF 텍스트에 툴팁 추가](/pdf/ko/cpp/pdf-tooltip/)
- [C++에서 FloatingBox를 사용하여 PDF 레이아웃 구성](/pdf/ko/cpp/floating-box/)
- [C++ 로 PDF 의 텍스트를 교체](/pdf/ko/cpp/replace-text-in-pdf/)
- [C++ 내의 PDF 텍스트 회전](/pdf/ko/cpp/rotate-text-inside-pdf/)
- [C++에서 PDF 텍스트 검색 및 추출](/pdf/ko/cpp/search-and-get-text-from-pdf/)
- [형식 PDF 텍스트(C++)](/pdf/ko/cpp/text-formatting-inside-pdf/)

추가 유형 및 멤버는 [C++ API 참조용 Aspose.PDF](https://reference.aspose.com/pdf/cpp/)를 참조하십시오.
