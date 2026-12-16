---
title: C++ で PDF の曲線図形を描画する
linktitle: 曲線を追加
type: docs
weight: 30
url: /ja/cpp/add-curve/
description: Aspose.PDF for C++ を使用して、点の配列からストロークと塗りつぶしの曲線を描画する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ でストロークおよび塗りつぶしの PDF 曲線を作成する
Abstract: Aspose.PDF for C++ で指定された座標配列から曲線を構築する方法を学びます。別々の例では、PDF を保存する前に輪郭色または塗りつぶし色を適用します。
---

## ストロークされた曲線を描画する

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 400×200 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成し、緑色の境界線を設定してください。
1. 8 つの指定された座標値から [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) を構築します。
1. [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) を通じてそのストローク色を設定し、Shapes に追加してください。
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) をページの段落に追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

## 塗りつぶされた曲線を描画する

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 緑色の枠線を持つ400×200の[Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)を作成してください。
1. 提供された座標配列から[Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/)を構築します。
1. FillColorをGreenYellowに設定し、曲線をShapesに追加してください。
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)をページの段落に追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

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
