---
title: "Нарисуйте PDF линии на C++"
linktitle: "Добавление линии"
type: docs
weight: 40
url: /ru/cpp/add-line/
description: "Нарисуйте пунктирную линию и диагонали, пересекающие всю страницу, и изучите пример отключенной линии с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Стиль PDF Линий и Рисование Диагоналей по Странице на C++"
Abstract: "Изучите, как настроить шаблон пунктирования линии и нарисовать диагонали по всей PDF-странице с помощью Aspose.PDF for C++. Также включается базовый пример линии с его инструкциями по рисованию, оставленными закомментированными."
---

## Базовая линия: пример отключенного источника

Создание страницы и все инструкции по рисованию закомментированы. Активный код создает только документ и вызывает Save(); он не рисует линию и не явно добавляет страницу.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Изучите закомментированную страницу, [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), и [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) инструкции по построению.
1. Просмотрите настроенные параметры пунктирной линии и добавление к фигурам.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Нарисуйте линию с пунктирным узором

Координаты исходной линии выходят за пределы объявленной ширины графика. Просмотрите размеры графика и поведение границ при адаптации этого примера.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Создайте прямоугольник размером 100 на 400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) и добавьте его в абзацы страницы.
1. Создайте [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) от (100, 100) до (200, 100).
1. Установите цвет обводки в красный.
1. Установите DashArray в {0, 1, 0} и DashPhase в 1 через [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Добавьте линию в Shapes.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Нарисуйте две диагонали по странице

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Установите все поля страницы в ноль.
1. Создайте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) с шириной и высотой страницы.
1. Прочитайте координаты углов прямоугольника страницы.
1. Создать два объекта [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/), соединяющих противоположные углы.
1. Добавьте обе линии в Shapes.
1. Добавьте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) в абзацы страницы.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
