---
title: "Проверка PDF ограничений формы в C++"
linktitle: "Проверка границ фигуры"
type: docs
weight: 70
url: /ru/cpp/checking-shape-bounds/
description: "Анализ предоставленного отключённого примера проверки, умещается ли форма внутри графа PDF, с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Анализ проверки ограничений формы графа в C++"
Abstract: "Изучение того, как предоставленный исходный код позволяет включить проверку ограничений и перехватывать исключение при добавлении прямоугольника с использованием Aspose.PDF for C++. Процедура проверки ограничений закомментирована и не выполняется функцией в представленном виде."
---

## Проверка ограничений: отключённый пример исходного кода

Создание страницы, настройка графа и проверка ограничений расположены внутри комментария. Активная функция не выполняет проверку ограничений и явно не добавляет страницу.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Изучите закомментированный фрагмент настройки для [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) размером 100 на 100.
1. Изучите чертеж [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/), расположенный в точке x = -1.
1. Проверьте вызов метода UpdateBoundsCheckMode() с ThrowExceptionIfDoesNotFit.
1. Изучите добавление фигур и обработчик System::Exception.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
