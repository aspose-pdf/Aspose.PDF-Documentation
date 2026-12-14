---
title: Dibujar formas de arco de PDF en C++
linktitle: Agregar arco
type: docs
weight: 10
url: /es/cpp/add-arc/
description: Dibujar arcos coloreados y construir un ejemplo de arco relleno en los gráficos PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear dibujos de arcos coloreados y rellenos en PDF con C++
Abstract: Aprenda cómo agregar formas de arco a un gráfico con Aspose.PDF for C++. Los ejemplos configuran colores de trazo y combinan un arco con segmentos de línea para un dibujo relleno.
---

## Dibujar arcos coloreados

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agregue una página.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 400 y déle un [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/). verde.
1. Cree tres objetos [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) con los centros, radios y ángulos suministrados.
1. Establezca un color de trazo diferente a través de cada arco [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)..
1. Agregue los arcos a la colección Shapes del gráfico.
1. Agregue el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Crear el dibujo del arco relleno

La fuente combina un arco y segmentos de línea; la línea es parte del dibujo relleno proporcionado.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 400 con un borde verde.
1. Agregue un [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) centrado en (100, 100) con radio 95 y ángulos 0 y 90.
1. Establezca su FillColor a GreenYellow.
1. Agregue un [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) a través de los tres puntos suministrados y establezca su FillColor.
1. Agregue el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
