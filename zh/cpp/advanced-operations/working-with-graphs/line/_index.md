---
title: "用 C++ 绘制 PDF 线"
linktitle: "添加直线"
type: docs
weight: 40
url: /zh/cpp/add-line/
description: "绘制虚线和跨页对角线，并使用 Aspose.PDF for C++ 检查禁用线示例。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "样式 PDF 在 C++ 中在页面上绘制线条和对角线"
Abstract: "学习如何配置虚线模式，并在 PDF 页面上使用 Aspose.PDF for C++ 绘制对角线。同时提供了一个基础线条示例，其绘图语句已注释掉。"
---

## 基础线条：禁用源示例

页面创建和所有绘图语句均已注释掉。仅激活的代码创建文档并调用 Save()；它不绘制线条，也不显式添加页面。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查注释的页面、[Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 和 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) 构造语句。
1. 审阅注释的虚线设置以及添加到 Shapes 中的内容。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 使用虚线模式绘制线条

源线条坐标超出了声明的图形宽度。在调整此示例时，请检查图形尺寸和边界行为。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 创建一个 100×400 的 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)，并将其添加到页面段落中。
1. 从 (100, 100) 到 (200, 100) 创建一个 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/)。
1. 将描边颜色设置为红色。
1. 通过 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) 将 DashArray 设置为 {0, 1, 0}，并将 DashPhase 设置为 1。
1. 向 Shapes 中添加该行。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 在页面上绘制两条对角线

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 将所有页面边距设置为零。
1. 创建一个宽度和高度等于页面尺寸的 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)。
1. 读取页面矩形的四个角坐标。
1. 构造两个 [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) 对象，连接相对的角点。
1. 将这两条线添加到 Shapes 中。
1. 将 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 添加到页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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
