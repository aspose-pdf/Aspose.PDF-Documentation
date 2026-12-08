---
title: "C++를 사용하여 PDF 텍스트 검색 및 추출"
linktitle: "텍스트 검색 및 가져오기"
type: docs
weight: 60
url: /ko/cpp/search-and-get-text-from-pdf/
description: "C++를 사용하여 PDF 텍스트 검색 및 추출, 조각 속성 검사, 정규식 사용, 일치하는 항목에 링크 추가"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF 텍스트 추출 및 검색 결과 검사"
Abstract: "추출된 문자열에는 TextAbsorber를, 텍스트 조각 및 해당 속성에는 TextFragmentAbsorber를 사용합니다. 예제는 페이지 및 영역 필터, 정규식, 여러 패턴, 스타일 검사, 하이퍼링크 및 페이지 이미지 출력을 다룹니다."
---

텍스트 문자열이 필요한 경우 TextAbsorber를, 개별 일치 항목, 위치 또는 글꼴 속성이 필요한 경우 TextFragmentAbsorber를 사용합니다. 예제는 기존 PDF 텍스트를 읽기만 하며, 스캔 이미지에 대한 OCR을 수행하지 않습니다. 이러한 C++ 예제에서의 페이지 인덱스는 1부터 시작합니다.

## 시작하기 전에

Aspose.PDF for C++를 사용하여 C++ 프로젝트를 구성하고, 가능하면 라이선스를 적용합니다. 해당 스니펫은 제공된 예제에서 파생된 독립적인 함수들입니다: 예제 프로젝트의 헤더 및 네임스페이스 한정자가 제거되었으나, PDF 작업은 그대로 보존되었습니다. 각 함수와 함께 표시된 헤더를 포함하고, 애플리케이션에서 해당 함수를 호출합니다. 필요 시, 헬퍼 함수는 동일한 블록 내에 포함됩니다.

기존 PDF 경로를 `inputFile`로 전달합니다. 페이지 2에 접근하는 예제는 최소 두 페이지를 필요로 합니다. 콘솔 전용 예제는 `outputFile`를 사용하지 않으며, 하이퍼링크 예제는 PDF를 작성하며, 페이지 렌더링 예제는 PNG 파일을 작성합니다.

여기서 사용되는 주요 API는 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/), [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)입니다.

## 텍스트 추출 및 조각 검사

### 모든 페이지의 특정 영역에서 텍스트 추출

순수 텍스트 추출 기능을 사용하고 추출 영역을 (0, 0, 842, 250)로 제한한 후 모든 페이지를 순회합니다. 추출된 문자열을 출력합니다. 콘솔 레이블이 있지만, 이는 조각 개수를 의미하지 않습니다.

1. PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) 추출 모드로 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)를 생성하세요.
1. 추출 범위를 사각형 (0, 0, 842, 250)으로 제한한 후 모든 페이지를 순회합니다.
1. 추출된 텍스트를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### 2페이지의 특정 영역에서 텍스트를 추출합니다

동일한 추출 설정 및 사각형을 사용하되, 2페이지만 대상으로 합니다. 입력 문서는 최소 두 페이지 이상 포함되어 있어야 합니다.

1. 최소 두 페이지를 포함하는 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) 모드에서 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)를 생성하세요.
1. 추출 영역을 직사각형(0, 0, 842, 250)으로 제한하고 2페이지를 조회합니다.
1. 추출된 텍스트를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### 텍스트 조각 속성 검사

모든 페이지를 조회하며 각 조각의 텍스트, 위치, X 및 Y 들여쓰기, 폰트 이름, 폰트 접근성 및 임베딩 플래그, 부분 집합 상태, 크기, 전경색을 출력합니다.

1. PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 사용하여 모든 페이지를 조회합니다.
1. 각 조각의 텍스트, 위치, 폰트 이름 및 플래그, 폰트 크기, 전경색을 읽으세요.
1. 수집된 속성을 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### 2페이지에서 문구를 찾습니다

2페이지에서 ‘whale’을 검색하고, 각 결과의 텍스트와 위치를 출력합니다.

1. 최소 두 페이지 이상을 포함하는 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, `whale`용 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 생성하세요.
1. 2페이지를 방문하여 각 일치 항목의 텍스트와 위치를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 방문 간에 absorber를 재사용합니다

1페이지에서 ‘whale’을 검색하고 누적된 결과를 출력합니다. 그런 다음 동일한 absorber를 사용하여 2페이지 및 전체 문서를 방문한 후 다시 출력합니다. 반복 방문 시 동일한 일치 항목이 누적될 수 있으며, 이는 페이지별로 중복 제거된 보고서가 아닙니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 absorber 문구를 `whale`로 설정하세요.
1. 페이지 1을 방문하여 일치하는 항목을 인쇄합니다.
1. 동일한 흡수체를 재사용하여 페이지 2를 방문한 후 전체 문서를 방문합니다.
1. 중복을 포함한 누적된 일치 항목을 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## 검색 문구 및 패턴

### 페이지 영역 내 문구 찾기

2페이지에서 (0, 0, 842, 250) 범위 내에서 'elephant'를 검색하고 각 일치 항목과 그 위치를 출력합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 `elephant`에 대해 (0, 0, 842, 250) 범위 내에 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 구성하세요.
1. 2페이지를 방문하여 각 일치 항목과 그 위치를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 정규식을 사용하여 검색

정규식 검색을 활성화한 상태에서 2페이지에서 패턴 \d\+\.\d\+를 사용하여 소수 숫자를 검색합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)에 십진수 패턴 `\d+\.\d+` 및 정규 표현식 검색을 구성하세요.
1. 2페이지를 방문하여 각 일치 항목과 그 위치를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 다중 패턴 검색

별도의 고래 및 코끼리 정규 표현식을 사용하여 모든 페이지를 검색합니다. 각 패턴 결과 집합을 RegexResults에서 읽어와 분할 텍스트와 위치를 인쇄합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, `whale` 및 `elephant`에 대해 별도의 정규 표현식을 갖는 흡수기를 생성하세요.
1. 모든 페이지를 방문하여 [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)에서 각 패턴의 일치 항목을 검색합니다.
1. 각 일치 항목의 텍스트와 위치를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## 검색 결과 사용 및 검사

### 매칭된 단어를 하이퍼링크로 변환하기

1쪽에서 고래 또는 코끼리를 검색하고, 각 매칭 결과를 파란색으로 설정하며 밑줄을 추가한 후, 매칭된 단어에 따라 위키백과 웹하이퍼링크(WebHyperlink)를 할당하세요. 수정된 PDF를 저장하세요.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, 1쪽에서 정규표현식을 사용해 `whale` 또는 `elephant`를 검색하세요.
1. 일치하는 각 프래그먼트를 파란색으로 스타일링하고 밑줄을 적용합니다.
1. 일치하는 단어에 대한 위키피디아 문서에 [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/)을 할당합니다.
1. PDF을(를) `outputFile`에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### 굵게 표시된 부분과 보이지 않는 프래그먼트를 검사합니다

1쪽을 방문하여 FontStyle이 Bold인 프래그먼트와 Invisible이 활성화된 프래그먼트를 인쇄합니다. 비교 시 정확한 Bold 값만을 대상으로 하며, 볼드 플래그를 포함하는 모든 조합은 포함하지 않습니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 1쪽에서 텍스트 프래그먼트를 수집하세요.
1. 글꼴 스타일이 `Bold`와 일치하는 프래그먼트의 텍스트를 인쇄합니다.
1. [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 플래그를 독립적으로 확인하고, 보이지 않음(invisible)으로 표시된 프래그먼트의 텍스트를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### 페이지를 렌더링하고 텍스트 좌표를 보고합니다

모든 페이지에서 공백이 아닌 텍스트 조각을 검색하고, 각 페이지를 150 DPI로 PNG로 렌더링한 뒤 조각 및 페이지 상단 Y 좌표를 인쇄합니다. 출력 파일 이름에 페이지 번호를 삽입할 수 있도록 .png로 끝나는 outputFile을 전달하세요. 제공된 구현은 하이라이트 주석을 그리지 않으며 강조 표시된 PDF을 저장하지 않습니다.

1. PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고, 정규 표현식 흡수기를 구성하여 공백이 아닌 텍스트 조각과 일치하도록 합니다.
1. 각 페이지를 방문하여 [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/)를 사용하여 150 DPI로 번호가 붙은 PNG로 렌더링하세요.
1. 일치하는 각 프래그먼트의 상단 Y 좌표를 페이지의 상단 Y 좌표와 함께 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## 관련 텍스트 주제

- [텍스트 작업](/pdf/ko/cpp/working-with-text/)
- [C++에서 PDF에 텍스트 추가하기](/pdf/ko/cpp/add-text-to-pdf-file/)
- [C++에서 PDF 텍스트에 툴팁 추가](/pdf/ko/cpp/pdf-tooltip/)
- [C++에서 FloatingBox를 사용하여 PDF 레이아웃 구성](/pdf/ko/cpp/floating-box/)
- [C++ 로 PDF 의 텍스트를 교체](/pdf/ko/cpp/replace-text-in-pdf/)
- [C++ 내의 PDF 텍스트 회전](/pdf/ko/cpp/rotate-text-inside-pdf/)
- [형식 PDF 텍스트(C++)](/pdf/ko/cpp/text-formatting-inside-pdf/)

추가 유형 및 멤버는 [C++ API 참조용 Aspose.PDF](https://reference.aspose.com/pdf/cpp/)를 참조하십시오.
