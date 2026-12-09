---
title: "检查 PDF 形状边界检查在 C++ 中的情况"
linktitle: "检查形状边界"
type: docs
weight: 70
url: /zh/cpp/checking-shape-bounds/
description: "审查提供的禁用示例，用于检查形状是否适合其 PDF 图形，使用 Aspose.PDF for C++。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "审查 C++ 中图形形状边界验证"
Abstract: "检查提供的源代码如何启用边界检查，并在添加一个 Aspose.PDF for C++ 的矩形时捕获异常。边界检查工作流程被注释掉，且作为提供的函数不执行。"
---

## 边界检查：禁用源代码示例

页面创建、图形设置和边界检查位于一个块注释内。当前活动函数不执行边界检查或显式添加页面。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 查看注释的设置，用于 100x100 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/)。
1. 查看位于 x = -1 处的图纸 [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/)。
1. 查看调用 UpdateBoundsCheckMode() 并设置 ThrowExceptionIfDoesNotFit。
1. 查看形状添加和 System::Exception 处理程序。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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
