---
title: C++で PDF の円形を描く
linktitle: 円を追加
type: docs
weight: 20
url: /ja/cpp/add-circle/
description: Aspose.PDF for C++ を使用して、PDF グラフに、輪郭のみの円またはテキスト入りの塗りつぶし円を追加します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で塗りつぶし PDF 円を描画し、ラベルを付ける
Abstract: PDF グラフで円形を作成する方法を学びます。Aspose.PDF for C++ を使用します。例では、輪郭色と塗りつぶし色を設定し、塗りつぶされた円にテキストラベルを添付します。
---

## アウトラインの円を描く

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成して、ページを追加してください。
1. 緑色の境界線を持つ 400×200 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成してください。
1. (100, 100) を中心にし、半径40の[Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/)を作成してください。
1. ストロークの色をGreenYellowに設定し、Shapesに追加してください。
1. ページの段落に [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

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

## テキスト付きの塗りつぶし円を描画する

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 400×200 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を、緑色の境界線とともに作成してください。
1. [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/)を作成し、[GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).を介してそのストロークと塗りつぶしを設定してください。
1. シェイプに、Circleを含む[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を割り当てます
1. 図形に円を追加してください。
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) をページの段落に追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で PDF を保存してください。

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
