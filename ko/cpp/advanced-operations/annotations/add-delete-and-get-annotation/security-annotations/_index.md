---
title: "C++에서의 보안 주석"
linktitle: "보안 주석"
type: docs
weight: 75
url: /ko/cpp/security-annotations/
description: "PDF 파일에서 수정 대상 텍스트 및 이미지 영역을 표시하고, 기존 수정 주석을 적용합니다. (Aspose.PDF for C++ 사용)"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 콘텐츠를 표시하고 수정 적용하기"
Abstract: "Aspose.PDF for C++를 사용하여 일치하는 텍스트와 선택한 이미지 영역을 수정 대상으로 표시하는 방법을 학습하세요. 별도의 예제에서는 수정 마커를 저장하는 경우와 첫 번째 페이지에 기존 수정을 적용하기 위해 Redact()를 호출하는 경우를 구분하여 설명합니다."
---

수정은 두 단계로 구성됩니다: 콘텐츠 표시 및 수정 적용. MarkTextRedaction 및 RedactArea는 Redact()를 호출하지 않고 수정 주석을 저장합니다. ApplyRedaction은 첫 번째 페이지에 기존 수정을 적용합니다.

MarkTextRedaction은 모든 페이지를 검색하는 반면, ApplyRedaction은 첫 번째 페이지만 처리합니다. 다른 페이지에 수정을 적용하려면 해당 반복 처리를 확장해야 합니다.

스니펫은 예제 네임스페이스와 포함된 파일을 그대로 유지합니다. 이 스니펫은 Aspose.PDF for C++ SDK가 구성되어 있다고 가정합니다. 기존 PDF를 여는 함수는 일반적으로 해당 문서의 첫 번째 페이지를 사용하며, 예상되는 텍스트, 주석 또는 미디어 리소스가 포함된 PDF를 제공해야 합니다. 좌표는 제공된 고정 장치(fixtures)에서 가져오며, 다른 문서에 대해서는 조정해야 합니다.

## 기존 수정(Redaction) 적용하기

첫 번째 페이지의 수정 주석을 수집한 후 저장하기 전에 각 주석을 적용합니다. Redact()가 호출되면 표시된 콘텐츠가 제거됩니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/)로 첫 번째 페이지의 주석을 필터링합니다.
1. 일치하는 항목을 [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/) 객체로 수집하세요.
1. 수집된 각 주석에 [Redact()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/redact/)를 호출하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용해 결과를 저장하세요.

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void ApplyRedaction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<RedactionAnnotation>> redactionAnnotations;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Redaction) {
            redactionAnnotations.push_back(ExplicitCast<RedactionAnnotation>(annotation));
        }
    }
    for (auto redactionAnnotation : redactionAnnotations) {
        redactionAnnotation->Redact();
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## 빨간색 검열을 위해 일치하는 텍스트 표시하기

정규식을 searchTerm으로 제공하여 모든 페이지를 검색합니다. 반복된 REDACTED 오버레이를 사용하여 검열 주석을 추가합니다. 이 기능은 실제 적용은 수행하지 않습니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 생성하고, searchTerm을 사용하여 정규식을 활성화하려면 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)를 사용하세요.
1. 문서 페이지를 검색하여 일치하는 텍스트 사각형을 가져옵니다.
1. 각 일치 항목에 대해 [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/)를 생성하고, 오버레이 및 색상을 구성하세요.
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/)를 사용하여 주석을 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void MarkTextRedaction(System::String inputFile, System::String outputFile, System::String searchTerm)
{
    auto document = MakeObject<Document>(inputFile);
    auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(searchTerm);
    auto textSearchOptions = MakeObject<TextSearchOptions>(true);
    textFragmentAbsorber->set_TextSearchOptions(textSearchOptions);
    document->get_Pages()->Accept(textFragmentAbsorber);

    for (auto textFragment : textFragmentAbsorber->get_TextFragments()) {
        auto page = textFragment->get_Page();
        auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, textFragment->get_Rectangle());
        redactionAnnotation->set_FillColor(Color::get_Gray());
        redactionAnnotation->set_BorderColor(Color::get_Red());
        redactionAnnotation->set_Color(Color::get_White());
        redactionAnnotation->set_OverlayText(u"REDACTED");
        redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
        redactionAnnotation->set_Repeat(true);
        page->get_Annotations()->Add(redactionAnnotation, true);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## 탈취를 위해 이미지 영역을 표시합니다

1페이지의 두 번째 이미지 배치 위치를 찾아 그 사각형 영역을 탈취를 위해 표시합니다. 최소한 두 개의 이미지 배치가 존재해야 합니다. 이름과는 달리 이 함수는 Redact()를 호출하지 않습니다.

1. PDF 입력을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/)로 첫 번째 페이지를 방문하세요.
1. 두 번째 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 사각형을 가져오세요.
1. [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/)를 생성하고 구성하세요.
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/)를 통해 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void RedactArea(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imagePlacementAbsorber = MakeObject<ImagePlacementAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    page->Accept(imagePlacementAbsorber);

    auto targetRect = imagePlacementAbsorber->get_ImagePlacements()->idx_get(2)->get_Rectangle();
    auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, targetRect);
    redactionAnnotation->set_FillColor(Color::get_Gray());
    redactionAnnotation->set_BorderColor(Color::get_Red());
    redactionAnnotation->set_Color(Color::get_White());
    redactionAnnotation->set_OverlayText(u"REDACTED");
    redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
    redactionAnnotation->set_Repeat(true);

    page->get_Annotations()->Add(redactionAnnotation, true);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```
