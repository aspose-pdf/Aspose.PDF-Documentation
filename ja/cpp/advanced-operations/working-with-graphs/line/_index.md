---
title: C++ で PDF の線を描画する
linktitle: 線を追加
type: docs
weight: 40
url: /ja/cpp/add-line/
description: Aspose.PDF for C++ を使用して破線を描画し、ページ全体にまたがる対角線を描画し、無効化された線の例を検証する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の線にスタイルを適用し、ページ全体にわたる対角線を描画する
Abstract: PDF ページに Aspose.PDF for C++ を使用して線の破線パターンを設定し、対角線を描画する方法を学習します。また、提供されている基本的な線の例も含めており、その描画ステートメントはコメントアウトされたままになっています。
---

## 基本線：無効化されたソース例

ページの作成とすべての描画ステートメントはコメントアウトされています。アクティブなコードはドキュメントを作成し、Save() を呼び出すだけで、線を描画したりページを明示的に追加したりしません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. コメントアウトされたページ、[Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), および [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) の構築ステートメントを確認してください。
1. コメントアウトされたダッシュ設定と Shapes への追加を確認してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

## ダッシュパターンで線を描く

ソースの行の座標が、宣言されたグラフの幅を超えています。この例を適用する際には、グラフの寸法と境界の動作を確認してください。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 100×400 の [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成し、ページの段落に追加してください。
1. (100, 100) から (200, 100) までの [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) を作成してください。
1. ストロークの色を赤に設定してください。
1. [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/). を通じて、DashArray を {0, 1, 0}、DashPhase を 1 に設定してください。
1. 図形に線を追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で PDF を保存してください。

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

## ページ全体にわたって2本の対角線を描画します

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. すべてのページ余白を0に設定してください。
1. ページの幅と高さを持つ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を作成してください。
1. ページの矩形のコーナー座標を読み取ってください。
1. 対角線で結ぶ [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) オブジェクトを2つ構築します。
1. 両方の線を Shapes に追加してください。
1. ページの段落に [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) を追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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
