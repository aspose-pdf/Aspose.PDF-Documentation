---
title: C++ における PDF のシェイプ境界チェックを検査する
linktitle: シェイプの境界をチェック
type: docs
weight: 70
url: /ja/cpp/checking-shape-bounds/
description: 提供された無効化サンプルを確認し、Aspose.PDF for C++ を使用してシェイプがその PDF グラフ内に収まるかどうかをチェックしてください。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++におけるグラフ形状の範囲境界検証の確認
Abstract: 提供されたソースが、Aspose.PDF for C++ を用いて矩形を追加する際に境界検証を有効にし、例外を捕捉する方法を確認します。境界検証ワークフローはコメントアウトされており、現状のままでは関数によって実行されません。
---

## 境界検証：無効化されたソース例

ページ作成、グラフ設定、境界チェックはブロックコメント内にあります。アクティブ関数は境界チェックを行わず、明示的にページを追加しません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. 100×100の[Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/).のコメント設定を確認
1. x = -1に配置された描画[Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/)を確認
1. ThrowExceptionIfDoesNotFit を使用した UpdateBoundsCheckMode() の呼び出しを確認
1. 形状の追加と System::Exception ハンドラを確認
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で PDF を保存してください。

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
