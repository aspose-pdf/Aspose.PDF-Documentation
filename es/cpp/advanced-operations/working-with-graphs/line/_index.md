---
title: Dibujar líneas PDF en C++
linktitle: Agregar Línea
type: docs
weight: 40
url: /es/cpp/add-line/
description: Dibujar una línea discontinua y diagonales que abarcan la página, y examinar un ejemplo de línea deshabilitada usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Estilizar líneas PDF y Dibujar Diagonales a lo largo de una Página en C++
Abstract: Aprenda cómo configurar un patrón de guiones de línea y dibujar diagonales a través de una página PDF con Aspose.PDF for C++. El ejemplo básico de línea suministrado también está incluido con sus declaraciones de dibujo comentadas.
---

## Línea básica: ejemplo de origen deshabilitado

La creación de la página y todas las declaraciones de dibujo están comentadas. El código activo solo crea un documento y llama a Save(); no dibuja una línea ni agrega explícitamente una página.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Inspecciona la página comentada, [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), y [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) declaraciones de construcción.
1. Revisa la configuración de guiones comentada y la adición a Shapes.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Dibuja una línea con un patrón de guiones

Las coordenadas de la línea de origen se extienden más allá del ancho declarado del gráfico. Revise las dimensiones del gráfico y el comportamiento de los límites al adaptar este ejemplo.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agregue una página.
1. Cree un 100-by-400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) y agrégelo a los párrafos de la página.
1. Cree un [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) de (100, 100) a (200, 100).
1. Establezca el color del trazo a rojo.
1. Establezca DashArray a {0, 1, 0} y DashPhase a 1 a través de [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Agregue la línea a Shapes.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Dibuja dos diagonales a través de una página

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y añade una página.
1. Establezca todos los márgenes de la página a cero.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) con el ancho y la altura de la página.
1. Lea las coordenadas de las esquinas del rectángulo de la página.
1. Construya dos [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) objetos que unan las esquinas opuestas.
1. Añada ambas líneas a Shapes.
1. Añada el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
