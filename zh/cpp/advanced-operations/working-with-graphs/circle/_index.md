---
title: 在 C++ 中绘制 PDF 圆形形状
linktitle: 添加圆形
type: docs
weight: 20
url: /zh/cpp/add-circle/
description: 使用 Aspose.PDF for C++ 向 PDF 图表添加带文本的描边圆形或填充圆形。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中绘制并标记填充的 PDF 圆形
Abstract: 了解如何使用 Aspose.PDF for C++ 在 PDF 图表中创建圆形形状。示例设置描边和填充颜色，并为填充圆形附加文本标签。
---

## 绘制描边圆形

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 创建一个 400×200 的 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)，并带有绿色边框。
1. 在 (100, 100) 处创建一个以 [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) 为中心、半径为 40 的对象。
1. 将其描边颜色设置为 GreenYellow，并将其添加到 Shapes 中。
1. 将 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 添加到页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 绘制一个带文字的实心圆

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 创建一个 400×200 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)，带绿色边框。
1. 创建一个 [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/)，并通过 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) 配置其描边和填充。
1. 将包含 Circle 的 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 分配给该形状。
1. 将圆形添加到 Shapes。
1. 将 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 添加到页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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
