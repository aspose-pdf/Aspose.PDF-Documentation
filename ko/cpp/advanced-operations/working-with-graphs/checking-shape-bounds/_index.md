---
title: "C++에서 PDF 도형의 경계 검사 검토"
linktitle: "도형 경계 확인"
type: docs
weight: 70
url: /ko/cpp/checking-shape-bounds/
description: "PDF 그래프 내에서 도형이 들어갈 수 있는지 확인하기 위해 제공된 비활성화된 예제 검토 (Aspose.PDF for C++ 사용)."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 그래프 도형 경계 유효성 검사 검토"
Abstract: "제공된 소스가 Aspose.PDF for C++를 사용하여 사각형을 추가할 때 경계 검사를 활성화하고 예외를 포착하는 방식 검토. 경계 검사 워크플로는 주석 처리되어 있으며, 제공된 상태 그대로는 함수에서 실행되지 않습니다."
---

## 경계 검사: 비활성화된 소스 예제

페이지 생성, 그래프 설정 및 경계 검사는 블록 주석 내에 포함되어 있습니다. 현재 활성화된 함수는 경계 검사를 수행하지 않으며, 명시적으로 페이지를 추가하지 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. 100×100 크기의 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)에 대한 주석 처리된 설정을 검토합니다.
1. x = -1 위치에 배치된 도면 [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/)를 검토합니다.
1. ThrowExceptionIfDoesNotFit 인수를 사용한 UpdateBoundsCheckMode() 호출을 검토합니다.
1. 도형 추가 및 System::Exception 처리기를 검토합니다.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckMode.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/exceptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CheckShapeBounds(String outputFile)
{
    auto document = MakeObject<Document>();
    /*auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 100.0);
    graph->set_Top(10);
    graph->set_Left(15);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1, Color::get_Black()));
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(-1, 0, 50, 50);
    rectangle->get_GraphInfo()->set_FillColor(Color::get_Tomato());
    try
    {
        graph->get_Shapes()->UpdateBoundsCheckMode(BoundsCheckMode::ThrowExceptionIfDoesNotFit);
        graph->get_Shapes()->Add(rectangle);
    }
    catch (const System::Exception &ex)
    {
        std::cout << ex->get_Message() << std::endl;
    }*/

    document->Save(outputFile);
}
```
