---
title: 在 C++ 中检查 PDF 形状边界
linktitle: 检查形状边界
type: docs
weight: 70
url: /zh/cpp/checking-shape-bounds/
description: 审阅提供的已禁用示例，检查使用 Aspose.PDF for C++ 时形状是否适合其 PDF 图形。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 审阅 C++ 中的图形形状边界验证
Abstract: 检查提供的源代码如何在使用 Aspose.PDF for C++ 添加矩形时启用边界检查并捕获异常。边界检查工作流已被注释掉，函数在提供的代码中不会执行它。
---

## 边界检查：已禁用的源示例

页面创建、图形设置和边界检查位于块注释中。活动函数未执行边界检查，也未显式添加页面。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查已注释的 100×100 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) 设置。
1. 审查位于 x = -1 的绘图 [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/)。
1. 检查对 UpdateBoundsCheckMode() 的调用，使用 ThrowExceptionIfDoesNotFit。
1. 审查形状的添加以及 System::Exception 处理程序。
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
