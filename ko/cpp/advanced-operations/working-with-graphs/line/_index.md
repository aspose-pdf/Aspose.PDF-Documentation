---
title: "PDF 라인을 C++로 그리기"
linktitle: "라인 추가"
type: docs
weight: 40
url: /ko/cpp/add-line/
description: "점선을 그리거나 페이지 전체에 걸친 대각선을 그리며, Aspose.PDF for C++를 사용한 비활성화된 라인 예제를 검토합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 라인에 스타일 적용 및 페이지 전체에 걸친 대각선 그리기"
Abstract: "PDF 라인의 점선 패턴을 구성하는 방법과 Aspose.PDF for C++를 사용하여 페이지 전체에 걸친 대각선을 그리는 방법을 배웁니다. 제공된 기본 라인 예제는 주석 처리된 그림 문장과 함께 제공됩니다."
---

## 기본 라인: 비활성화된 소스 예제

페이지 생성 및 모든 그리기 문장이 주석 처리되었습니다. 활성화된 코드는 문서만 생성하고 Save()를 호출하며, 라인을 그리거나 명시적으로 페이지를 추가하지 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. 주석이 추가된 페이지인 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 및 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/)의 작성 문장을 검토합니다.
1. 주석이 추가된 대시 설정 및 도형(Shapes)에 대한 추가 내용을 검토합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddLine(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto line = MakeObject<Line>(MakeArray<float>({100, 100, 200, 100}));
    line->get_GraphInfo()->set_DashArray(MakeArray<int>({0, 1, 0}));
    line->get_GraphInfo()->set_DashPhase(1);
    graph->get_Shapes()->Add(line);

    document->Save(outputFile);
}
```

## 대시 패턴을 사용하여 선을 그립니다

원본 선 좌표가 선언된 그래프 너비를 초과합니다. 이 예제를 적용할 때 그래프 치수 및 범위 동작을 검토하십시오.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 100x400 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 생성하여 페이지 문단에 추가하세요.
1. (100, 100)에서 (200, 100)까지 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/)를 생성하세요.
1. stroke 색상을 빨간색으로 설정하세요.
1. DashArray를 {0, 1, 0}으로, DashPhase를 1로 설정하며, 이는 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)를 통해 이루어집니다.
1. 모양에 줄을 추가하세요.
1. PDF을(를) [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddDottedDashedLine(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto line = MakeObject<Line>(MakeArray<float>({100, 100, 200, 100}));
    line->get_GraphInfo()->set_Color(Color::get_Red());
    line->get_GraphInfo()->set_DashArray(MakeArray<int>({0, 1, 0}));
    line->get_GraphInfo()->set_DashPhase(1);
    graph->get_Shapes()->Add(line);

    document->Save(outputFile);
}
```

## 페이지에 두 대각선을 그립니다

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을(를) 만들고 페이지를 추가하세요.
1. 모든 페이지 여백을 0으로 설정하세요.
1. 페이지 가로 및 세로 크기로 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)을(를) 만드세요.
1. 페이지 사각형 꼭짓점 좌표를 읽으세요.
1. [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) 두 개의 객체를 생성하여 서로 반대편 모서리를 연결합니다.
1. 생성한 두 선을 도형(Shapes)에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 객체를 페이지 문단에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void DrawLineAcrossPage(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->get_Margin()->set_Left(0);
    page->get_PageInfo()->get_Margin()->set_Right(0);
    page->get_PageInfo()->get_Margin()->set_Bottom(0);
    page->get_PageInfo()->get_Margin()->set_Top(0);

    auto graph = MakeObject<Graph>(page->get_PageInfo()->get_Width(), page->get_PageInfo()->get_Height());
    const float x1 = static_cast<float>(page->get_Rect()->get_LLX());
    const float x2 = static_cast<float>(page->get_Rect()->get_URX());
    const float y1 = static_cast<float>(page->get_Rect()->get_URY());
    const float y2 = static_cast<float>(page->get_Rect()->get_LLY());
    auto line = MakeObject<Line>(MakeArray<float>({x1, y1, x2, y2}));
    graph->get_Shapes()->Add(line);

    auto line2 = MakeObject<Line>(MakeArray<float>({x1, y2, x2, y1}));
    graph->get_Shapes()->Add(line2);
    page->get_Paragraphs()->Add(graph);

    document->Save(outputFile);
}
```
