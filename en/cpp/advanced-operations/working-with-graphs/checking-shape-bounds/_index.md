---
title: Inspect PDF shape bounds checking in C++
linktitle: Check Shape Bounds
type: docs
weight: 70
url: /cpp/checking-shape-bounds/
description: Check whether a rectangle fits inside a PDF graph and handle an out-of-bounds shape with Aspose.PDF for C++.
lastmod: "2026-12-27"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Review Graph Shape Bounds Validation in C++
Abstract: Enable bounds checking before adding a rectangle to a PDF graph. Catch the exception when the rectangle extends past the left edge and save the graph without the rectangle.
---

## Check whether a rectangle fits inside a graph

The rectangle starts at x = -1, so its left edge falls outside the graph. The example prints `Bounds not fit. Container dimensions: 100x100` and saves a PDF showing only the graph border.

1. Create a PDF document and add a page.
1. Add a 100-by-100 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) with a black border to the page.
1. Create a 50-by-50 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) at (-1, 0).
1. Call `UpdateBoundsCheckMode()` on the shapes collection with `BoundsCheckMode::ThrowExceptionIfDoesNotFit`.
1. Try to add the rectangle. Catch `System::Exception` and print its message.
1. Save the PDF with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
    auto page = document->get_Pages()->Add();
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
    }

    document->Save(outputFile);
}
```
