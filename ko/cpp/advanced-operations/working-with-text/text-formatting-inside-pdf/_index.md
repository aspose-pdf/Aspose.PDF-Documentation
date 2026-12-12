---
title: "형식 PDF C++ 텍스트"
linktitle: "텍스트 서식"
type: docs
weight: 70
url: /ko/cpp/text-formatting-inside-pdf/
description: "C++를 사용하여 PDF 텍스트 간격을 제어하고 목록을 생성하며 각주 및 미주를 추가하며 페이지 레이아웃과 탭을 구성합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 간격, 목록, 각주 및 미주, 페이지 레이아웃을 서식 지정합니다."
Abstract: "TextState, TextParagraph 및 관련 레이아웃 API로 텍스트를 서식 지정합니다. 예제에서는 줄 간격 및 문자 간격, 텍스트 및 마크업 목록, 각주 및 미주, 인라인 콘텐츠, 단락 구성 및 사용자 정의 탭 중지를 보여줍니다."
---

Aspose.PDF for C++을 사용하여 텍스트 간격을 제어하고 구조화된 페이지 콘텐츠를 생성합니다. 이 예제에서는 목록, 각주 및 미주, 레이아웃 설정을 포함한 새 문서를 생성합니다. 글꼴 스타일, 색상 및 테두리는 텍스트 삽입 가이드를 참조하십시오.

## 시작하기 전에

Aspose.PDF for C++를 사용하여 C++ 프로젝트를 구성하고, 가능하면 라이선스를 적용합니다. 해당 스니펫은 제공된 예제에서 파생된 독립적인 함수들입니다: 예제 프로젝트의 헤더 및 네임스페이스 한정자가 제거되었으나, PDF 작업은 그대로 보존되었습니다. 각 함수와 함께 표시된 헤더를 포함하고, 애플리케이션에서 해당 함수를 호출합니다. 필요 시, 헬퍼 함수는 동일한 블록 내에 포함됩니다.

목적지 PDF 경로를 `outputFile`로 전달합니다. 대부분의 함수는 자체적으로 텍스트를 생성하며 `inputFile`를 사용하지 않습니다. 텍스트, 이미지 또는 글꼴을 읽는 예외적인 함수들은 아래에 설명되어 있습니다. 각 예제에서 지정된 글꼴이 존재하는지 확인하십시오.

여기서 사용되는 주요 API는 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/), [TextFormattingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/), [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/)입니다.

## 줄 간격 및 문자 간격

### 줄 간격 설정

lorem.txt를 입력 디렉터리에서 읽되, 해당 파일이 존재하지 않을 경우 대체 텍스트를 사용합니다. 조각에 12포인트 글꼴 크기와 줄 간격 값 16을 설정합니다.

1. 페이지를 생성하고 `lorem.txt`를 로드하거나, 대체 텍스트를 사용하세요.
1. 조각의 글꼴 크기를 12포인트로 설정하고, [LineSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)를 16으로 설정하세요.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto loremPath = System::IO::Path::Combine(inputFile, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    auto textFragment = MakeObject<TextFragment>(text);
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_LineSpacing(16);
    page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

### 글꼴 기반 줄 간격 모드를 비교합니다

inputDir에서 HPSimplified.ttf 및 lorem.txt를 읽어들입니다. 두 개의 프래그먼트에 각각 FontSize 및 FullSize 줄 간격 모드를 사용합니다. lorem.txt는 대체 텍스트가 있지만, 폰트 파일이 필수적으로 필요합니다.

1. 페이지를 생성하고 `HPSimplified.ttf`를 열어 `lorem.txt`를 읽거나 대체 텍스트를 사용하세요.
1. 로드된 폰트를 사용하여 두 개의 프래그먼트를 생성하고, 하나는 `FontSize` 모드, 다른 하나는 [FullSize](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/) 모드로 구성하세요.
1. 두 프래그먼트 모두를 페이지 문단에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSpecificCase(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fontFile = System::IO::Path::Combine(inputDir, String(u"HPSimplified.ttf"));
    auto loremPath = System::IO::Path::Combine(inputDir, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    {
        auto fontStream = System::IO::File::OpenRead(fontFile);
        auto font = FontRepository::OpenFont(fontStream, FontTypes::TTF);

        auto fragment1 = MakeObject<TextFragment>(text);
        fragment1->get_TextState()->set_Font(font);
        fragment1->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment1->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FontSize);
        page->get_Paragraphs()->Add(fragment1);

        auto fragment2 = MakeObject<TextFragment>(text);
        fragment2->get_TextState()->set_Font(font);
        fragment2->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment2->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FullSize);
        page->get_Paragraphs()->Add(fragment2);
    }

    document->Save(outputFile);
}
```

### 프래그먼트에 문자 간격을 설정합니다

포함된 makeCharacterSpacingFragment 헬퍼를 사용하여 문자 간격 값이 각각 2.0, 1.0 및 0.75포인트인 세 개의 프래그먼트를 추가합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 한 페이지로 구성된 문서를 생성하세요.
1. `makeCharacterSpacingFragment()`를 사용하여 간격 값이 각각 2.0점, 1.0점, 0.75점인 세 개의 프래그먼트를 생성하세요.
1. 세 개의 프래그먼트를 모두 페이지 단락에 추가하세요.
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

static SharedPtr<TextFragment> makeCharacterSpacingFragment(float spacing)
{
    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(spacing);
    return fragment;
}

void CharacterSpacingUsingTextFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(2.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(1.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(0.75f));

    document->Save(outputFile);
}
```

### 단락 내에서 문자 간격을 설정합니다

2점 문자 간격 값을 프래그먼트에 적용하고, 단어 단위 줄 바꿈이 적용된 단락 사각형에 추가한 후 TextBuilder를 사용하여 렌더링합니다.

1. 페이지를 생성하고, [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)를 사용하여 단어 단위 줄 바꿈이 적용된 단락 사각형을 구성하세요.
1. 텍스트 프래그먼트의 [CharacterSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_characterspacing/)를 2점으로 설정하고, 이를 단락의 줄로 추가하세요.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 단락을 추가하세요.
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

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CharacterSpacingUsingTextParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(100, 700, 500, 750, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(2.0f);

    paragraph->AppendLine(fragment);
    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

## 목록을 생성합니다

### 번호가 매겨진 텍스트 목록 생성

네 개의 텍스트 항목에 1부터 시작하는 번호를 접두사로 붙이고, 이를 단어 자동 줄 바꿈이 적용된 TextParagraph의 각 줄로 추가합니다. 목록 마커는 의미론적 태그가 붙은 목록 요소가 아니라 일반 텍스트입니다.

1. 페이지를 생성하고 단어 단위로 줄 바꿈되는 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)를 구성하세요.
1. 네 개의 각 항목에 1부터 시작하는 번호를 접두사로 붙이고, 이를 별도의 줄로 추가합니다.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 단락을 추가하세요.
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
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (int i = 0; i < items->get_Length(); i++)
    {
        auto fragment =
            MakeObject<TextFragment>(String::Format(u"{0}", i + 1) + String(u". ") + items[i]);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### 글머리 기호 스타일의 텍스트 목록 생성

네 개의 항목 앞에 하이픈을 추가하고 이를 단어 단위로 줄 바꿈되는 TextParagraph에 추가합니다. 마커는 리터럴 텍스트입니다.

1. 페이지를 생성하고 단어 단위로 줄 바꿈되는 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)를 구성하세요.
1. 네 개의 각 항목 앞에 하이픈을 추가하고 이를 별도의 줄로 추가합니다.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 사용하여 단락을 추가하세요.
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
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (auto item : items)
    {
        auto fragment = MakeObject<TextFragment>(String(u"- ") + item);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### 넘버링이 적용된 HTML 목록을 생성합니다

네 개의 항목을 포함하는 순서화된 목록을 HtmlFragment를 사용하여 렌더링합니다.

1. 페이지를 생성하고 네 개의 항목을 포함하는 순서화된 목록을 포함하는 [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/)를 구성하세요.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
void CreateNumberedListHtmlVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String htmlList = String(u"<ol><li>First item in the list</li>") +
                      String(u"<li>Second item with more text to demonstrate wrapping behavior.</li>") +
                      String(u"<li>Third item</li><li>Fourth item</li></ol>");
    page->get_Paragraphs()->Add(MakeObject<HtmlFragment>(htmlList));
    document->Save(outputFile);
}
```

### LaTeX 문장 부호 목록을 생성합니다

TeXFragment를 사용하여 LaTeX itemize 환경에 네 가지 항목을 렌더링합니다.

1. 페이지를 생성하고 `itemize` 환경에 네 가지 항목을 갖는 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)를 구축합니다.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{itemize}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{itemize}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

### 번호가 매겨진 LaTeX 목록을 생성합니다

TeXFragment를 사용하여 LaTeX enumerate 환경에 네 가지 항목을 렌더링합니다.

1. 페이지를 생성하고 `enumerate` 환경에 네 가지 항목을 갖는 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)를 구축합니다.
1. 이 프래그먼트를 페이지의 단락에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{enumerate}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{enumerate}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

## 각주 및 끝주

### 각주 추가

각주(FootNote)를 통해 TextFragment에 노트를 부착한 후, IsInLineParagraph가 활성화된 또 다른 프래그먼트를 추가합니다.

1. 페이지를 생성하고, [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 통해 텍스트 프래그먼트에 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)를 부착합니다.
1. 프래그먼트를 페이지에 추가한 후, [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)가 활성화된 연속 프래그먼트를 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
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

void AddFootnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    page->get_Paragraphs()->Add(textFragment);

    auto inlineText =
        MakeObject<TextFragment>(String(u" This is another text after footnote in the same paragraph."));
    inlineText->set_IsInLineParagraph(true);
    inlineText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    inlineText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(inlineText);

    document->Save(outputFile);
}
```

### 주석의 스타일 지정

주석에 고유한 TextState를 할당하여 폰트를 Times New Roman, 크기 10포인트, 전경색 빨강, 기울임 꼴 스타일로 설정한 후 주요 내용 조각에 부착합니다.

1. 페이지 및 주요 텍스트용 텍스트 조각을 생성하세요.
1. 노트의 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 10포인트 Times New Roman, 빨간색 이탤릭체 텍스트로 설정하세요.
1. 노트를 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)에 할당하고 페이지에 프래그먼트를 추가합니다.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomTextStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);

    auto note = MakeObject<Note>(String(u"This is the footnote content with custom text style."));
    auto noteTextState = MakeObject<TextState>();
    noteTextState->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    noteTextState->set_FontSize(10);
    noteTextState->set_ForegroundColor(Color::get_Red());
    noteTextState->set_FontStyle(FontStyles::Italic);
    note->set_TextState(noteTextState);
    textFragment->set_FootNote(note);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### 사용자 정의 각주 표시 기호를 설정합니다

각주를 생성하고 해당 텍스트 표시 기호를 세 개의 별표(*)로 설정합니다.

1. 페이지를 생성하고, 주 프래그먼트에 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)를 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 통해 연결합니다.
1. 노트의 `Text` 표시 기호를 세 개의 별표(*)로 설정하고 페이지에 텍스트 프래그먼트를 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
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

void AddFootnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    textFragment->get_FootNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    auto anotherText = MakeObject<TextFragment>(String(u" This is another text without footnote."));
    anotherText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    anotherText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(anotherText);

    document->Save(outputFile);
}
```

### 각주 구분선 스타일 지정

GraphInfo를 빨간색 2포인트 점선으로 설정하여 페이지의 NoteLineStyle을 지정한 후, 각주가 있는 두 개의 단편을 추가합니다.

1. 페이지를 생성하고, 빨간색 2포인트 점선 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)을(를) 구성하세요.
1. 줄 설정을 페이지의 [NoteLineStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)에 할당합니다.
1. 각주가 있는 두 개의 텍스트 단편을 페이지에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithCustomLineStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto graphInfo = MakeObject<GraphInfo>();
    graphInfo->set_LineWidth(2);
    graphInfo->set_Color(Color::get_Red());
    graphInfo->set_DashArray(MakeArray<int>({3}));
    graphInfo->set_DashPhase(1);
    page->set_NoteLineStyle(graphInfo);

    auto text1 = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    text1->set_FootNote(MakeObject<Note>(String(u"foot note for text 1")));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(String(u"This is yet another sample text with a footnote."));
    text2->set_FootNote(MakeObject<Note>(String(u"foot note for text 2")));
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### 이미지와 테이블을 각주에 추가합니다

입력 디렉터리에서 logo.jpg를 읽어옵니다. 20×20포인트 이미지, 인라인 텍스트 및 2행 테이블로 구성된 노트 단락 컬렉션을 생성한 후, 해당 노트를 프래그먼트에 첨부합니다.

1. 본문 텍스트 프래그먼트가 포함된 페이지를 생성하고, [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)를 준비합니다.
1. 노트의 단락에 20×20포인트 이미지(`logo.jpg`에서 가져옴), 인라인 텍스트 및 2행 테이블을 추가하세요.
1. 노트를 본문 조각에 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 통해 첨부하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithImageAndTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    page->get_Paragraphs()->Add(text);

    auto note = MakeObject<Note>();

    auto imageNote = MakeObject<Image>();
    imageNote->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    imageNote->set_FixHeight(20);
    imageNote->set_FixWidth(20);
    note->get_Paragraphs()->Add(imageNote);

    auto textNote = MakeObject<TextFragment>(String(u"This is the footnote content."));
    textNote->get_TextState()->set_FontSize(20);
    textNote->set_IsInLineParagraph(true);
    note->get_Paragraphs()->Add(textNote);

    auto table = MakeObject<Table>();
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,1"));
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,2"));
    note->get_Paragraphs()->Add(table);

    text->set_FootNote(note);
    document->Save(outputFile);
}
```

### 끝말넣기 추가

EndNote를 통해 노트를 첨부하고 입력 디렉터리에서 lorem.txt 5부를 본문 콘텐츠로 추가합니다. 이 예제는 lorem.txt가 필요합니다.

1. 페이지를 생성하고, 주 프래그먼트에 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)를 [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 통해 연결합니다.
1. 입력 디렉터리에서 `lorem.txt`를 읽어와 본문 텍스트로 5부를 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

### 사용자 정의 주말 기호 설정

주말을 연결하고, 해당 주말의 텍스트 기호를 세 개의 별표(*)로 설정한 후, 입력 디렉터리에서 lorem.txt를 다섯 개 복사하여 추가합니다.

1. 페이지를 생성하고, 주 프래그먼트에 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)를 [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 통해 연결합니다.
1. 주말의 `Text` 기호를 세 개의 별표(*)로 설정하세요.
1. `lorem.txt`를 읽어 그 내용을 바디 텍스트로 다섯 개 복사하여 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    textFragment->get_EndNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

## 레이아웃 및 페이지 제어

### 새 페이지에 표를 시작합니다

다섯 행, 세 열의 표를 생성하고, 이를 페이지 단락에 추가하기 전에 IsInNewPage를 설정합니다.

1. 페이지를 포함하는 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, 세 열과 셀 테두리를 구성하는 표를 설정하세요.
1. 다섯 행을 채우고 표에 [IsInNewPage](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)를 활성화합니다.
1. 표를 페이지 문단에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ForceNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String(u"150 150 150"));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));

    for (int i = 0; i < 5; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 1"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 2"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 3"));
    }

    table->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 인라인 텍스트와 이미지 결합

logo.jpg을(를) 입력 디렉터리에서 읽어옵니다. 초기 텍스트 조각, 인라인으로 크기가 30×30포인트인 이미지, 인라인 계속 조각, 그리고 새 문단을 시작하는 최종 조각을 추가합니다.

1. 페이지를 생성하고 여는 텍스트 조각을 추가하세요.
1. `logo.jpg`을(를) 30×30포인트 크기의 이미지로 불러오고, 이미지와 계속 조각에 [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)을(를) 활성화하세요.
1. 이미지와 계속 조각을 추가한 후, 최종 조각을 새 문단으로 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingInlineParagraphProperty(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment1 = MakeObject<TextFragment>(String(u"This is the first part of the paragraph. "));
    fragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment1->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment1);

    auto image = MakeObject<Image>();
    image->set_IsInLineParagraph(true);
    image->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    image->set_FixHeight(30);
    image->set_FixWidth(30);
    page->get_Paragraphs()->Add(image);

    auto fragment2 = MakeObject<TextFragment>(String(u"This is the second part of the same paragraph."));
    fragment2->set_IsInLineParagraph(true);
    fragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment2->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment2);

    auto fragment3 = MakeObject<TextFragment>(String(u"This is a new paragraph."));
    fragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment3->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment3);

    document->Save(outputFile);
}
```

### 두 열 PDF을(를) 생성합니다

가로 구분선과 제목을 추가한 후, 캡션과 lorem.txt 복사본 다섯 개를 두 열 FloatingBox 내에 배치합니다. 열 너비는 230포인트, 열 간격은 5포인트를 사용합니다.

1. 페이지 여백을 설정하고, 페이지를 추가한 후 가로 구분선과 제목을 삽입합니다.
1. 두 개의 230포인트 열과 5포인트 간격을 갖는 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)을(를) 구성하세요.
1. 캡션과 `lorem.txt` 복사본 다섯 개를 상자에 추가한 후, 이를 페이지에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateMultiColumnPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(40);
    document->get_PageInfo()->get_Margin()->set_Right(40);
    auto page = document->get_Pages()->Add();
    auto rule = MakeObject<Aspose::Pdf::Drawing::Graph>(500.0, 2.0);
    rule->get_Shapes()->Add(MakeObject<Aspose::Pdf::Drawing::Line>(MakeArray<float>({1, 2, 500, 2})));
    page->get_Paragraphs()->Add(rule);
    auto heading = MakeObject<TextFragment>(u"How to Steer Clear of Money Scams");
    heading->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    heading->get_TextState()->set_FontSize(18);
    page->get_Paragraphs()->Add(heading);
    auto box = MakeObject<FloatingBox>();
    box->get_ColumnInfo()->set_ColumnCount(2);
    box->get_ColumnInfo()->set_ColumnSpacing(u"5");
    box->get_ColumnInfo()->set_ColumnWidths(u"230 230");
    auto caption = MakeObject<TextFragment>(u"By A Googler (The Official Google Blog)");
    caption->get_TextState()->set_FontSize(8);
    caption->get_TextState()->set_LineSpacing(2);
    box->get_Paragraphs()->Add(caption);
    auto text = System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; ++i) box->get_Paragraphs()->Add(MakeObject<TextFragment>(text));
    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 사용자 지정 탭 정지를 사용하여 텍스트를 정렬합니다

100, 200 및 300 포인트에 정지점을 정의하고, 오른쪽, 가운데, 왼쪽 정렬을 각각 실선, 대시, 점선 리더와 함께 사용합니다. #$TAB 자리표시자를 사용하여 헤더와 데이터 텍스트를 정렬합니다.

1. 페이지를 생성하고 [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/)를 사용하여 100, 200 및 300 포인트에 정지점을 정의합니다.
1. 정지점을 각각 실선, 대시, 점선 리더와 함께 오른쪽, 가운데, 왼쪽 정렬로 설정하세요.
1. 탭 중지 위치를 사용하여 헤더 및 데이터 조각을 작성하고, `#$TAB`를 사용하여 텍스트를 정렬하세요.
1. 해당 조각을 페이지 문단에 추가하세요.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomTabStops(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto tabStops = MakeObject<TabStops>();
    auto tabStop1 = tabStops->Add(100);
    tabStop1->set_AlignmentType(TabAlignmentType::Right);
    tabStop1->set_LeaderType(TabLeaderType::Solid);

    auto tabStop2 = tabStops->Add(200);
    tabStop2->set_AlignmentType(TabAlignmentType::Center);
    tabStop2->set_LeaderType(TabLeaderType::Dash);

    auto tabStop3 = tabStops->Add(300);
    tabStop3->set_AlignmentType(TabAlignmentType::Left);
    tabStop3->set_LeaderType(TabLeaderType::Dot);

    auto header =
        MakeObject<TextFragment>(String(u"This is an example of forming table with TAB stops"), tabStops);
    auto text0 = MakeObject<TextFragment>(String(u"#$TABHead1 #$TABHead2 #$TABHead3"), tabStops);
    auto text1 = MakeObject<TextFragment>(String(u"#$TABdata11 #$TABdata12 #$TABdata13"), tabStops);

    auto text2 = MakeObject<TextFragment>(String(u"#$TABdata21 "), tabStops);
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data22 ")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data23")));

    page->get_Paragraphs()->Add(header);
    page->get_Paragraphs()->Add(text0);
    page->get_Paragraphs()->Add(text1);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

## 관련 텍스트 주제

- [텍스트 작업](/pdf/ko/cpp/working-with-text/)
- [C++에서 PDF에 텍스트 추가하기](/pdf/ko/cpp/add-text-to-pdf-file/)
- [C++에서 PDF 텍스트에 툴팁 추가](/pdf/ko/cpp/pdf-tooltip/)
- [C++에서 FloatingBox를 사용하여 PDF 레이아웃 구성](/pdf/ko/cpp/floating-box/)
- [C++ 로 PDF 의 텍스트를 교체](/pdf/ko/cpp/replace-text-in-pdf/)
- [C++ 내의 PDF 텍스트 회전](/pdf/ko/cpp/rotate-text-inside-pdf/)
- [C++에서 PDF 텍스트 검색 및 추출](/pdf/ko/cpp/search-and-get-text-from-pdf/)

추가 유형 및 멤버는 [C++ API 참조용 Aspose.PDF](https://reference.aspose.com/pdf/cpp/)를 참조하십시오.
