---
title: "PDF 링크를 C++에서 업데이트"
linktitle: "링크 업데이트"
type: docs
weight: 20
url: /ko/cpp/update-links/
description: "PDF 링크 색상 변경, 링크 영역 내 텍스트 재색상 및 Aspose.PDF for C++를 사용하여 웹 대상 URI 업데이트"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 링크 모양 및 URI 대상 수정"
Abstract: "Aspose.PDF for C++를 사용하여 첫 번째 페이지에서 링크 주석 색상, 텍스트 모양 및 웹 대상 업데이트. 텍스트 색상 샘플은 링크 사각형을 확장하고 결과 영역에서 텍스트 조각을 검색합니다."
---

이 예제는 1페이지의 기존 링크를 수정합니다. 링크 주석이 포함된 PDF를 사용하며, URI 업데이트는 GoToURIAction이 있는 링크에만 적용됩니다.

파일을 저장하는 예제를 실행하기 전에 Aspose.PDF for C++ SDK를 구성하고 출력 디렉터리를 생성합니다. 코드 스니펫은 프로젝트 실행기 헤더를 생략하고, 소스 포함문, 함수 매개변수, 좌표 및 액션 설정을 유지합니다.

## 링크 주석 색상 변경

페이지 1의 각 링크 주석을 빨간색으로 설정합니다. 파일 이름과는 달리, 이 샘플은 색상(Color)만 변경하며, 테두리 두께나 점선 설정은 변경하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1 주석을 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/)로 필터링합니다.
1. 일치하는 개체를 [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/)로 캐스팅합니다.
1. 주석 [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/set_color/)를 빨간색으로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateBorder(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            linkAnnotation->set_Color(Color::get_Red());
        }
    }

    document->Save(outputFile);
}
```

## 링크 영역의 텍스트 색상 변경

각 페이지의 링크에 대해, 해당 사각형을 모든 측면에서 2단위씩 확장하고 일치하는 텍스트 조각을 빨간색으로 설정합니다. 이 코드는 주석 사각형 자체를 수정하며, 근처 텍스트를 포함할 수 있습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 각 링크 주석의 사각형을 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)를 통해 가져오세요.
1. 는 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 속성을 통해 좌표를 확장합니다.
1. 는 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 생성하고 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)로 제한합니다.
1. 는 1번 페이지를 열고 각 프래그먼트의 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 전경색을 빨간색으로 설정하세요.
1. 는 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void LinkAnnotationUpdateTextColor(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            auto rect = annotation->get_Rect();
            rect->set_LLX(rect->get_LLX() - 2);
            rect->set_LLY(rect->get_LLY() - 2);
            rect->set_URX(rect->get_URX() + 2);
            rect->set_URY(rect->get_URY() + 2);
            absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(rect));
            absorber->Visit(document->get_Pages()->idx_get(1));
            for (const auto& textFragment : absorber->get_TextFragments()) {
                textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
            }
        }
    }

    document->Save(outputFile);
}
```

## 웹 링크 목적지를 업데이트합니다

는 1번 페이지의 기존 GoToURIAction 대상을 https://www.aspose.com.로 변경합니다. 다른 종류의 링크 액션은 건너뜁니다.

1. 는 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1의 [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) 개체에 대한 필터입니다.
1. [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/)에 대해 각 동작을 확인하세요.
1. [URI](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/set_uri/)를 대체 URL로 설정하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateWebDestination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                action->set_URI(u"https://www.aspose.com");
            }
        }
    }
    document->Save(outputFile);
}
```
