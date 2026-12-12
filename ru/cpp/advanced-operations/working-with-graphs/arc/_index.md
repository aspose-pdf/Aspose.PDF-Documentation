---
title: "Рисование дуг PDF на C++"
linktitle: "Добавление дуги"
type: docs
weight: 10
url: /ru/cpp/add-arc/
description: "Рисование цветных дуг и построение заполненного примера дуги внутри PDF графиков с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создание цветных и закрашенных дуговых рисунков в PDF с использованием C++"
Abstract: "Узнайте, как добавлять дуговые фигуры в график с помощью Aspose.PDF for C++. В примерах настраиваются цвета контура и комбинируются дуги с отрезками прямых для получения закрашенного изображения."
---

## Рисование цветных дуг

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавить страницу.
1. Создайте график размером 400 на 400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) и задайте ему зеленый [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/).
1. Создайте три объекта [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) с заданными центрами, радиусами и углами.
1. Установите для каждой дуги [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) отдельный цвет контура.
1. Добавьте дуги в коллекцию Shapes графика.
1. Добавьте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) в абзацы страницы.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Создание рисунка заполненной дуги

Источник объединяет дугу и отрезки линий; линия является частью предоставленного заполненного рисунка.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавить страницу.
1. Создайте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) размером 400 на 400 с зелёной рамкой.
1. Добавьте [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) с центром в точке (100, 100), радиусом 95 и углами 0 и 90.
1. Установите его FillColor в GreenYellow.
1. Добавьте [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/), проходящий через три указанные точки, и установите его FillColor.
1. Добавьте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) в абзацы страницы.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
