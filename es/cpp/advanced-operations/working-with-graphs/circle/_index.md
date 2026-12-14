---
title: Dibujar formas de círculo PDF en C++
linktitle: Agregar círculo
type: docs
weight: 20
url: /es/cpp/add-circle/
description: Agregar un círculo delineado o un círculo relleno con texto a un PDF gráfico usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dibujar y etiquetar círculos PDF rellenos en C++
Abstract: Aprenda cómo crear formas de círculo en un PDF gráfico con Aspose.PDF for C++. Los ejemplos establecen colores de contorno y de relleno y adjuntan una etiqueta de texto a un círculo relleno.
---

## Dibujar un círculo delineado

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 200 con un borde verde.
1. Cree un [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) centrado en (100, 100) con un radio de 40.
1. Establezca su color de trazo a GreenYellow y añádelo a Shapes.
1. Agregue el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCircle(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Dibujar un círculo relleno con texto

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y añadir una página.
1. Cree un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 200 con un borde verde.
1. Cree un [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) y configurar su trazo y relleno a través de [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Asigne un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) que contiene Circle a la forma.
1. Añada el círculo a Shapes.
1. Agregue el [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) a los párrafos de la página.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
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

void AddCircleFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    circle->get_GraphInfo()->set_FillColor(Color::get_Green());
    circle->set_Text(MakeObject<TextFragment>(u"Circle"));
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
