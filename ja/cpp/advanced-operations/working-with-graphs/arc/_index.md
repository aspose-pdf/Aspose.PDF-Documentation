---
title: "C++でPDFの弧形状を描画する"
linktitle: "弧の追加"
type: docs
weight: 10
url: /ja/cpp/add-arc/
description: "色付き弧の描画と、PDFグラフ内でAspose.PDF for C++を使用して塗りつぶし弧の例を構築する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++でPDFに色付きおよび塗りつぶし弧の描画を作成する"
Abstract: "Aspose.PDF for C++を使用してグラフに弧形状を追加する方法を学びます。この例ではストローク色を設定し、弧と線分を組み合わせて塗りつぶし描画を行います。"
---

## 色付きの弧を描画する

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 400×400 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成し、绿色の [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) を付与する。
1. 指定された中心、半径、角度を持つ3つの [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) オブジェクトを作成してください。
1. 各弧 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) に対して異なる線の色を設定してください。
1. 弧をグラフの Shapes コレクションに追加してください。
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) をページの段落に追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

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

## 塗りつぶした弧の描画の作成

ソースは弧と線分を組み合わせます。線分は供給された塗りつぶし描画の一部です。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 緑色の枠線を持つ 400×400 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成してください。
1. [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) を座標 (100, 100) に中心を置き、半径95、角度0および90で追加してください。
1. 塗りつぶし色をGreenYellowに設定してください。
1. 提供された3点を通る[Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/)を追加し、その塗りつぶし色を設定してください。
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)をページの段落に追加してください。
1. PDFを[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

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
