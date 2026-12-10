---
title: "Нарисуйте PDF линии на C++"
linktitle: "Добавление линии"
type: docs
weight: 40
url: /ru/cpp/add-line/
description: "Нарисуйте пунктирную линию и диагонали, охватывающие всю страницу, а также изучите пример отключенной линии с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Оформите PDF линии и нарисуйте диагонали по всей странице на C++"
Abstract: "Узнайте, как настроить шаблон пунктирной линии и рисовать диагонали по всей странице PDF с помощью Aspose.PDF for C++. Пример базовой линии, предоставленный в этом руководстве, также включён, при этом операторы рисования оставлены закомментированными."
---

## Базовая линия: пример отключенного источника

Инструкции создания страницы и все операции рисования закомментированы. Активный код лишь создает документ и вызывает Save(); линия не рисуется, и страница не добавляется явно.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Проанализируйте закомментированные страницы, [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) и [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/), а также инструкции их построения.
1. Ознакомьтесь с закомментированными настройками пунктирной линии и добавлением элементов в Shapes.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Рисование линии с пунктирным узором

Координаты исходной линии выходят за пределы объявленной ширины графика. При адаптации этого примера обратите внимание на размеры и поведение границ графика.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавить страницу.
1. Создайте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) размером 100 на 400 и добавьте его в абзацы страницы.
1. Создайте [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) из точки (100, 100) в точку (200, 100).
1. Установите цвет обводки красным.
1. Установите DashArray равным {0, 1, 0}, а DashPhase — 1 через [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Добавьте линию в Shapes.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Нарисуйте две диагонали по всей странице

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавить страницу.
1. Установите все поля страницы равными нулю.
1. Создайте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) с шириной и высотой страницы.
1. Прочитайте координаты углов прямоугольника страницы.
1. Создать два объекта [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/), соединяющих противоположные углы.
1. Добавьте обе линии в Shapes.
1. Добавьте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) в абзацы страницы.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
