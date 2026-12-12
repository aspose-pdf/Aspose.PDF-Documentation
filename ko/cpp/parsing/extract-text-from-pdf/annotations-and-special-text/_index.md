---
title: "C++에서 주석 및 특수 텍스트 추출"
linktitle: "주석 및 특수 텍스트"
type: docs
weight: 40
url: /ko/cpp/annotation-and-special-text/
description: "Aspose.PDF for C++를 사용하여 PDF에서 강조된 텍스트, 도장 외관 텍스트, 그리고 위 첨자 또는 아래 첨자 플래그를 읽어옵니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF를 사용하여 강조된 텍스트, 도장 텍스트 및 텍스트 플래그 읽기"
Abstract: "Aspose.PDF for C++를 사용하여 강조된 텍스트와 도장 외관 텍스트를 읽는 방법을 알아봅니다. 추가 예제에서는 페이지 텍스트를 추출하고, 텍스트 조각을 검사하여 위 첨자 및 아래 첨자 플래그를 확인합니다."
---

Aspose.PDF for C++를 사용하여 PDF에서 강조된 텍스트, 도장 외관 텍스트, 그리고 위 첨자 또는 아래 첨자 플래그를 읽어옵니다.

## 강조된 텍스트 추출

1페이지에 하이라이트 주석으로 표시된 텍스트를 읽습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지의 주석을 반복 처리합니다.
1. 하이라이트 주석을 선택하고 이를 [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/)로 캐스팅합니다.
1. [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/)를 호출하고 결과를 인쇄합니다.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHighlightedText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            auto highlightAnnotation = System::ExplicitCast<Aspose::Pdf::Annotations::HighlightAnnotation>(annotation);
            System::Console::WriteLine(highlightAnnotation->GetMarkedText());
        }
    }
}
```

## 스탬프 외형 텍스트 추출

1페이지의 스탬프 주석 일반 외형에서 텍스트를 읽습니다.

이 작업은 추출 가능한 텍스트를 포함하는 적절한 일반 외형이 필요하며, 이미지 전용 스탬프에 대한 OCR을 수행하지 않습니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 주석을 순회하며 스탬프를 선택하세요.
1. [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)를 생성하세요.
1. 일반 모양 항목 N을 가져와 XForm으로 캐스팅합니다.
1. 흡수체를 사용하여 모양에 접근하고 텍스트를 출력하세요.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AppearanceDictionary.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StampAnnotation.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/XForm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractStampText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Stamp) {
            auto textAbsorber = MakeObject<TextAbsorber>();
            auto ap = annotation->get_Appearance()->idx_get(u"N");
            textAbsorber->Visit(System::ExplicitCast<XForm>(ap));
            System::Console::WriteLine(textAbsorber->get_Text());
        }
    }
}
```

## 특수 텍스트를 포함한 페이지 텍스트 추출

선택한 페이지에서 텍스트 조각을 추출하여 결합된 텍스트를 저장합니다.

함수 이름이 ExtractSuperSubText이지만, 이 예제는 페이지의 모든 텍스트를 추출하며 상标(superscript) 또는 하标(subscript)를 필터링하지 않습니다.

1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 생성하세요.
1. 페이지 번호를 선택하고 흡수체를 사용하여 Accept()를 호출하세요.
1. 추출된 텍스트를 출력 파일에 기록합니다.

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>


using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubText(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```

## 상标(서스크립트) 및 하标(서브스크립트) 플래그를 검사합니다

선택된 페이지의 각 프래그먼트에 대해 텍스트 및 서식 플래그를 보고합니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. pageNumber을(를) [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)로 처리합니다.
1. 추출된 프래그먼트를 반복합니다.
1. 각 프래그먼트의 텍스트와 텍스트 상태에서 상표(서스크립트) 및 하표(서브스크립트) 플래그를 읽으세요.
1. 작성된 세부 사항을 출력 파일에 기록합니다.

```cpp
#include <system/console.h>
#include <system/io/file.h>
#include <system/text/string_builder.h>
#include <system/environment.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubDetails(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    auto details = MakeObject<System::Text::StringBuilder>();
    for (auto& fragment : absorber->get_TextFragments()) {
        details->Append(u"Text: '")->Append(fragment->get_Text())
            ->Append(u"' | Superscript: ")->Append(fragment->get_TextState()->get_Superscript())
            ->Append(u" | Subscript: ")->Append(fragment->get_TextState()->get_Subscript())
            ->Append(System::Environment::get_NewLine());
    }
    System::IO::File::WriteAllText(outputFile, details->ToString());
}
```
