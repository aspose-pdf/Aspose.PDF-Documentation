---
title: "Проверка проверки границ формы PDF в C++"
linktitle: "Проверка границ формы"
type: docs
weight: 70
url: /ru/cpp/checking-shape-bounds/
description: "Просмотреть предоставленный отключенный пример для проверки, помещается ли форма внутри её графа PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Просмотреть проверку границ формы графа в C++"
Abstract: "Проверить, как предоставленный исходный код включал бы проверку границ и перехватывал исключение при добавлении прямоугольника с Aspose.PDF for C++. Процесс проверки границ закомментирован и не выполняется функцией в предоставленном виде."
---

## Проверка границ: пример отключённого кода

Создание страницы, настройка графа и проверка границ находятся внутри блочного комментария. Активная функция не выполняет проверку границ и явно не добавляет страницу.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Осмотрите прокомментированную настройку для [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) размером 100 на 100.
1. Проверьте чертёж [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/), расположенный при x = -1.
1. Осмотрите вызов UpdateBoundsCheckMode() с ThrowExceptionIfDoesNotFit.
1. Проверьте добавление формы и обработчик System::Exception.
1. Сохраните PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
