---
title: "C++에서 PDF 원 모양 그리기"
linktitle: "원 추가"
type: docs
weight: 20
url: /ko/cpp/add-circle/
description: "Aspose.PDF for C++를 사용하여 PDF 그래프에 테두리가 있는 원 또는 텍스트가 있는 채워진 원 추가하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 채워진 PDF 원 그리기 및 레이블링하기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 그래프에서 원 모양을 생성하는 방법 학습하기. 예제에서는 테두리 색상과 채움색을 설정하고, 채워진 원에 텍스트 레이블을 추가합니다."
---

## 테두리만 있는 원 그리기

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 생성 후 페이지 추가하기.
1. 400x200 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 녹색 테두리로 생성하세요.
1. (100, 100)을 중심으로 반지름 40인 [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/)를 생성하세요.
1. 그 스트로크 색상을 GreenYellow로 설정하고 Shapes에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지 문단에 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCircle(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## 텍스트가 포함된 채워진 원을 그립니다

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 400x200 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 녹색 테두리로 생성하세요.
1. [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/)를 생성하고 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)를 통해 그 그리기와 채우기를 설정하세요.
1. 원을 포함하는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 도형에 할당합니다.
1. 원을 Shapes에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지의 단락에 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;
using namespace Aspose::Pdf::Text;

void AddCircleFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    circle->get_GraphInfo()->set_FillColor(Color::get_Green());
    circle->set_Text(MakeObject<TextFragment>(u"Circle"));
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
