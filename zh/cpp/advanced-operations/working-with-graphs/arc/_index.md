---
title: "使用 C++ 绘制 PDF 弧形形状"
linktitle: "添加弧线"
type: docs
weight: 10
url: /zh/cpp/add-arc/
description: "使用 Aspose.PDF for C++ 绘制彩色弧线，并在 PDF 图形中构建填充弧线示例。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 在 PDF 中创建彩色和填充的弧线绘制。"
Abstract: "学习如何在图中添加弧形形状 Aspose.PDF for C++。示例配置描边颜色，并将弧形与线段结合以实现填充绘图。"
---

## 绘制彩色弧线

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 创建一个 400x400 的 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)，并赋予其绿色 [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)。
1. 使用提供的中心、半径和角度创建三个 [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) 对象。
1. 通过每个弧线 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) 设置不同的描边颜色。
1. 将弧线添加到图形的 Shapes 集合中。
1. 将 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 添加到页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 创建填充的弧线图

源图结合了弧线和线段；线段是所提供填充图的一部分。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 创建一个 400×400 的 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)，带有绿色边框。
1. 在 (100, 100) 处添加一个 [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/)，半径为 95，角度为 0 和 90。
1. 将其 FillColor 设置为 GreenYellow。
1. 通过提供的三个点添加一个 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) 并设置其 FillColor。
1. 将 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 添加到页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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
