---
title: C++ で PDF の楕円を描画する
linktitle: 楕円の追加
type: docs
weight: 60
url: /ja/cpp/add-ellipse/
description: Aspose.PDF for C++ を使用して、テキストラベル付きの輪郭と塗りつぶしの楕円を作成します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ を使用して PDF で楕円形を描画、塗りつぶし、ラベル付けする
Abstract: Aspose.PDF for C++ で楕円形を追加し、色を設定する方法を学びます。このページには、テキストでラベル付けされたアウトラインの例、重なり合う塗りつぶし楕円形、および別の無効化されたテキスト書式設定サンプルが含まれています。
---

## 楕円形を描画し、1つの形状にラベルを付ける

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 400×400 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を緑色の枠線付きで作成してください。
1. 指定された位置と寸法を使用して、2 つの [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) オブジェクトを作成してください。
1. それらのストロークの色を設定してください。
1. 楕円（Ellipse）を含む [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を最初の図形に割り当ててください。
1. 両方の図形をグラフに追加してください。
1. ページの段落に [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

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

## 塗りつぶされた楕円を描画します

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 緑の枠線を持つ400×400の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成してください。
1. 2つの [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) オブジェクトを作成してください。
1. FillColor値をGreenYellowとDarkRedに設定してください。
1. 楕円をShapesに追加してください。
1. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) をページの段落に追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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
