---
title: Dibujar formas de curva PDF en C++
linktitle: Agregar curva
type: docs
weight: 30
url: /es/cpp/add-curve/
description: Dibujar curvas con trazo y relleno a partir de matrices de puntos usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear curvas PDF con trazo y relleno en C++
Abstract: Aprenda cómo construir una Curva a partir de la matriz de coordenadas suministrada en Aspose.PDF for C++. Los ejemplos separados aplican un color de contorno o un color de relleno antes de guardar el PDF.
---

## Dibujar una curva con trazo

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y añada una página.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 200 con un borde verde.
1. Construya un [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) a partir de los ocho valores de coordenadas suministrados.
1. Establezca su color de trazo mediante [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) y añádalo a Shapes.
1. Añada el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Curve.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCurve(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto curve1 = MakeObject<Curve>(MakeArray<float>({10, 10, 50, 60, 70, 10, 100, 120}));
    curve1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(curve1);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Dibujar una curva rellena

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y añadir una página.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 200 con un borde verde.
1. Construir un [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) a partir del arreglo de coordenadas suministrado.
1. Establezca FillColor a GreenYellow y añadir la curva a Shapes.
1. Agregue el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Curve.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCurveFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto curve1 = MakeObject<Curve>(MakeArray<float>({10, 10, 50, 60, 70, 10, 100, 120}));
    curve1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(curve1);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
