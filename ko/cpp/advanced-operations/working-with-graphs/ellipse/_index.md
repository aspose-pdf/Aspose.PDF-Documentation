---
title: "C++에서 PDF 타원 그리기"
linktitle: "타원 추가"
type: docs
weight: 60
url: /ko/cpp/add-ellipse/
description: "Aspose.PDF for C++를 사용하여 텍스트 레이블이 있는 윤곽선 및 채워진 타원 생성하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF에서 타원 모양 그리기, 채우기 및 레이블링하기"
Abstract: "Aspose.PDF for C++에서 타원 모양 추가 방법 및 색상 설정 방법을 학습하세요. 이 페이지에는 텍스트 레이블이 붙은 윤곽선 예제, 겹치는 채워진 타원, 그리고 별도로 비활성화된 텍스트 서식 샘플이 포함되어 있습니다."
---

## 타원 그리기 및 하나의 모양에 레이블 붙이기

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 생성 및 페이지 추가하기.
1. 400×400 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 녹색 테두리와 함께 생성하세요.
1. 지정된 위치 및 치수를 사용하여 두 개의 [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) 객체를 생성하세요.
1. 각각의 선 색상을 설정하세요.
1. 타원(Ellipse)을 포함하는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 첫 번째 도형에 할당합니다.
1. 두 도형 모두를 그래프에 추가하세요.
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 페이지 문단에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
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

void AddEllipse(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(150, 100, 120, 60);
    ellipse1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    ellipse1->set_Text(MakeObject<TextFragment>(u"Ellipse"));
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(50, 50, 18, 300);
    ellipse2->get_GraphInfo()->set_Color(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## 채워진 타원을 그립니다

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 녹색 테두리가 있는 400×400 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 생성하세요.
1. 두 개의 [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) 객체를 생성하세요.
1. 해당FillColor 값을 GreenYellow 및 DarkRed로 설정하세요.
1. Shapes에 타원을 추가하세요.
1. 페이지 단락에 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateEllipseFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(100, 100, 120, 180);
    ellipse1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(200, 150, 180, 120);
    ellipse2->get_GraphInfo()->set_FillColor(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
