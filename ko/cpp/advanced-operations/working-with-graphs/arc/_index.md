---
title: "C++에서 PDF 아크 도형 그리기"
linktitle: "아크 추가"
type: docs
weight: 10
url: /ko/cpp/add-arc/
description: "PDF 그래프 내에 Aspose.PDF for C++를 사용하여 색상이 있는 아크를 그려Filled Arc 예제 생성하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++로 PDF 내 색상 및 채워진 아크 도형 그리기 생성"
Abstract: "Aspose.PDF for C++를 사용하여 그래프에 아크 도형을 추가하는 방법 학습하기. 예제에서는 스트로크 색상을 설정하고, 아크를 선 세그먼트와 결합하여 채워진 그림을 구성합니다."
---

## 색상 있는 아크 그리기

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 생성 후 페이지 추가하기.
1. 400×400 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 생성하고 녹색 [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)를 부여합니다.
1. 지정된 중심, 반지름 및 각도를 가진 세 개의 [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) 객체를 생성하세요.
1. 각 곡선 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)에 대해 서로 다른 텍스트 색상을 설정하세요.
1. 곡선을 그래프 Shapes 컬렉션에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지 paragraphs에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 통해 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Arc.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddArc(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto arc1 = MakeObject<Arc>(100, 100, 95, 0, 90);
    arc1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(arc1);

    auto arc2 = MakeObject<Arc>(100, 100, 90, 70, 180);
    arc2->get_GraphInfo()->set_Color(Color::get_DarkBlue());
    graph->get_Shapes()->Add(arc2);

    auto arc3 = MakeObject<Arc>(100, 100, 85, 120, 210);
    arc3->get_GraphInfo()->set_Color(Color::get_Red());
    graph->get_Shapes()->Add(arc3);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## 채워진 곡선 도면 생성

소스는 곡선과 선 세그먼트를 결합하며, 선은 제공된 채워진 도면의 일부입니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 크기가 400×400이고 녹색 테두리가 있는 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 생성하세요.
1. 중심 좌표가 (100, 100)이고 반지름이 95, 각도가 0 및 90인 [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/)를 추가하세요.
1. 의 FillColor를 GreenYellow로 설정하세요.
1. 공급된 세 점을 통해 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/)를 추가하고, 해당 FillColor를 설정하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지 문단에 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Arc.h>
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

void AddArcFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto arc = MakeObject<Arc>(100, 100, 95, 0, 90);
    arc->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(arc);

    auto line = MakeObject<Line>(MakeArray<float>({195, 100, 100, 100, 100, 195}));
    line->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(line);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
