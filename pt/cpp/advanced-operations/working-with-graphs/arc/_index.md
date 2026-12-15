---
title: Desenhar formas de arco PDF em C++
linktitle: Adicionar Arco
type: docs
weight: 10
url: /pt/cpp/add-arc/
description: Desenhar arcos coloridos e construir um exemplo de arco preenchido dentro de gráficos PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar desenhos de arcos coloridos e preenchidos em PDF com C++
Abstract: Aprenda como adicionar formas de arco a um gráfico com Aspose.PDF for C++. Os exemplos configuram cores de contorno e combinam um arco com segmentos de linha para um desenho preenchido.
---

## Desenhar arcos coloridos

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 400 e dê a ele uma [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/). verde.
1. Crie três objetos [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) com os centros, raios e ângulos fornecidos.
1. Defina uma cor de traço diferente para cada arco [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)..
1. Adicione os arcos à coleção Shapes do gráfico.
1. Adicione o [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) às parágrafos da página.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Criar o desenho do arco preenchido

A origem combina um arco e segmentos de linha; a linha faz parte do desenho preenchido fornecido.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicionar uma página.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 400 com uma borda verde.
1. Adicione um [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) centralizado em (100, 100), com raio 95 e ângulos 0 e 90.
1. Defina seu FillColor como GreenYellow.
1. Adicione um [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) através dos três pontos fornecidos e defina seu FillColor.
1. Adicione o [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aos parágrafos da página.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
