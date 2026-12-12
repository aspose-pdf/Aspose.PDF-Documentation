---
title: "C++에서 워터마크 주석"
linktitle: "워터마크 주석"
type: docs
weight: 70
url: /ko/cpp/watermark-annotations/
description: "텍스트 워터마크 주석 추가 후 사각형을 검사하고, PDF 페이지에서 Aspose.PDF for C++를 사용하여 워터마크 주석을 삭제합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 텍스트 워터마크 주석 생성 및 관리"
Abstract: "Aspose.PDF for C++를 사용하여 다중 행 텍스트 워터마크 주석 추가하고, 글꼴, 크기, 색상 및 불투명도를 구성합니다. 예제는 워터마크 주석 사각형을 읽고 첫 번째 페이지에서 워터마크 주석을 삭제합니다."
---

세 줄의 텍스트를 포함하는 워터마크 주석 생성 후 워터마크 사각형을 검사하거나 첫 번째 페이지에서 워터마크 주석을 제거합니다. 생성 예제는 Arial 폰트, 25포인트 크기, 파란색 텍스트 및 0.5의 불투명도를 사용합니다.

스니펫은 예제 네임스페이스 및 포함 파일을 유지합니다. Aspose.PDF for C++ SDK가 구성되었음을 전제로 합니다. 기존 PDF를 여는 함수는 일반적으로 첫 번째 페이지를 사용하며, 예상되는 텍스트, 주석 또는 미디어 리소스가 포함된 PDF를 제공해야 합니다. 좌표는 제공된 고정 장치에서 가져오므로 다른 문서에 맞게 조정해야 합니다.

## 워터마크 주석 추가

페이지 1에 Arial 폰트 25포인트, 불투명도 0.5로 세 줄짜리 파란색 워터마크 배치.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 열기.
1. 대상 사각형을 사용하여 [WatermarkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/) 생성.
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/)(으)로 추가.
1. [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 폰트, 크기 및 색상으로 구성.
1. [SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/settextandstate/)로 불투명도 설정 및 텍스트 줄 공급.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과 저장.

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WatermarkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto watermarkAnnotation = MakeObject<WatermarkAnnotation>(
            page,
            MakeObject<Rectangle>(100, 100, 400, 200, true));

    page->get_Annotations()->Add(watermarkAnnotation);

    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Color::get_Blue());
    textState->set_FontSize(25);
    textState->set_Font(FontRepository::FindFont(u"Arial"));

    watermarkAnnotation->set_Opacity(0.5);
    watermarkAnnotation->SetTextAndState(MakeArray<String>({u"HELLO", u"Line 1", u"Line 2"}), textState);

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```

## 워터마크 주석 가져오기

첫 번째 페이지에서 워터마크 주석을 찾아서 해당 경계 사각형을 인쇄합니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 모음을 순회하세요.
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/)를 사용하여 주석을 필터링합니다.
1. 일치하는 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 사각형을 읽고 출력하세요.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            std::cout << a->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Watermark
```

## 워터마크 주석을 삭제합니다

첫 번째 페이지의 워터마크 주석을 수집한 후, 수집된 객체를 삭제합니다. 열거 중에는 수집된 모음이 수정되지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 모음을 순회하며 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/)로 필터링합니다.
1. 컬렉션을 수정하기 전에 일치하는 주석을 수집하세요.
1. [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/)를 사용하여 수집한 각 주석을 삭제하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            toDelete.push_back(a);
        }
    }
    for (auto a : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(a);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```
