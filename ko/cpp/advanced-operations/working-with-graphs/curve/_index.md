---
title: "C++로 PDF 곡선 도형 그리기"
linktitle: "곡선 추가"
type: docs
weight: 30
url: /ko/cpp/add-curve/
description: "Aspose.PDF for C++를 사용하여 점 배열로부터 스토크(stroked) 및 채워진(filled) 곡선 그리기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++로 스토크 및 채워진 PDF 곡선 생성하기"
Abstract: "Aspose.PDF for C++에서 제공된 좌표 배열로부터 곡선을 구성하는 방법 배우기.PDF를 저장하기 전에 개요(outline) 색상 또는 채우기(fill) 색상을 적용하는 별도의 예제."
---

## 스토크된 곡선 그리기

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 생성 후 페이지 추가하기.
1. 크기 400×200인 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 녹색 테두리를 통해 생성하세요.
1. 제공된 8개의 좌표 값으로 [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/)를 구성합니다.
1. [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)를 통해 stroke color를 설정하고, Shapes에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지 단락에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 통해 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Curve.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCurve(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto curve1 = MakeObject<Curve>(MakeArray<float>({10, 10, 50, 60, 70, 10, 100, 120}));
    curve1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(curve1);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## 채워진 곡선 그리기

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 크기 400×200인 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 녹색 테두리를 통해 생성하세요.
1. 공급된 좌표 배열에서 [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/)를 생성합니다.
1. 채우기 색상(FillColor)을 GreenYellow로 설정하고 곡선을 Shapes에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지 단락에 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Curve.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCurveFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto curve1 = MakeObject<Curve>(MakeArray<float>({10, 10, 50, 60, 70, 10, 100, 120}));
    curve1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(curve1);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
