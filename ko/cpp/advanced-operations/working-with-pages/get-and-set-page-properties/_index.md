---
title: "C++에서 PDF 페이지 속성 검사"
linktitle: "페이지 속성 가져오기 및 설정"
type: docs
weight: 70
url: /ko/cpp/get-and-set-page-properties/
description: "페이지 수, 페이지 박스, 회전 및 색상 유형 검사 및 Aspose.PDF for C++를 사용하여 생성된 문서의 페이지 수를 저장 전에 계산합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지 박스, 회전, 페이지 수 및 색상 읽기"
Abstract: "Aspose.PDF for C++를 사용하여 페이지 박스, 회전, 페이지 수 및 색상 유형을 검사하는 방법을 알아봅니다. 예제는 생성된 문서의 저장 전 페이지 수도 계산합니다."
---

페이지 수, 페이지 박스, 회전 및 색상 유형 검사 및 Aspose.PDF for C++를 사용하여 생성된 문서의 페이지 수를 저장 전에 계산합니다.

## 페이지 박스 및 회전 검사

이 예제는 C++17 구조화된 바인딩(structured bindings)을 사용합니다. 페이지 속성 변경에 대해서는 이 섹션에서 페이지 크기, 잘라내기 및 회전 가이드를 참조하십시오.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 선택하세요.
1. ArtBox, BleedBox, CropBox, MediaBox, TrimBox 및 Rect를 읽으세요.
1. 각 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)의 크기 및 좌표를 인쇄합니다.
1. 페이지 번호와 회전 각도를 인쇄합니다.

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## 페이지 개수를 읽습니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)에서 읽기 수 카운트.
1. 페이지 수를 인쇄합니다.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## 저장 전에 페이지 수를 계산합니다

이는 메모리 내에서 문서를 생성하며, 입력 PDF가 필요 없고 출력 파일을 저장하지 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 단락 300개를 추가하세요.
1. 생성된 콘텐츠를 레이아웃하기 위해 [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/)를 호출하세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 개수를 읽어 출력하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## 페이지 색상 유형 검사

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 모두 순회하세요.
1. ColorType을 읽어 [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) 열거형과 비교하세요.
1. 각 페이지의 분류를 출력하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
