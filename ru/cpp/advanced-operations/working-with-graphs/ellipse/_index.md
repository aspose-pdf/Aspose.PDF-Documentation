---
title: "Рисование эллипсов в PDF на C++"
linktitle: "Рисование эллипсов"
type: docs
weight: 60
url: /ru/cpp/add-ellipse/
description: "Создать контурные и закрашенные эллипсы с текстовой меткой с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Нарисовать, закрасить и добавить метку эллипсам с помощью PDF в C++"
Abstract: "Узнайте, как добавлять эллиптические фигуры и настраивать их цвета в Aspose.PDF for C++. На странице приведен пример контура с текстовой меткой, несколько перекрывающихся закрашенных эллипсов, а также отдельный образец отключенного форматирования текста."
---

## Рисование эллипсов и добавление подписи к одной фигуре

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Создайте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) размером 400 на 400 с зелёной рамкой.
1. Создайте два объекта [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) с использованием указанных координат и размеров.
1. Настройте цвета их обводок.
1. Назначьте первому объекту [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), содержащий элемент Ellipse.
1. Добавьте обе фигуры на график.
1. Добавьте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) в абзацы страницы.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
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

void AddEllipse(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(150, 100, 120, 60);
    ellipse1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    ellipse1->set_Text(MakeObject<TextFragment>(u"Ellipse"));
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(50, 50, 18, 300);
    ellipse2->get_GraphInfo()->set_Color(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Рисование эллипсов с заливкой

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Создайте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) размером 400 на 400 с зелёной рамкой.
1. Создайте два объекта [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/).
1. Установите их значения FillColor равными GreenYellow и DarkRed.
1. Добавьте эллипсы в коллекцию Shapes.
1. Добавьте [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) в абзацы страницы.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateEllipseFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(100, 100, 120, 180);
    ellipse1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(200, 150, 180, 120);
    ellipse2->get_GraphInfo()->set_FillColor(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
