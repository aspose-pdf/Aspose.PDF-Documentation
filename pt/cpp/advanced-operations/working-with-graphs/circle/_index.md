---
title: Desenhar formas circulares PDF em C++
linktitle: Adicionar Círculo
type: docs
weight: 20
url: /pt/cpp/add-circle/
description: Adicionar um círculo contornado ou um círculo preenchido com texto a um gráfico PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Desenhar e Rotular Círculos Preenchidos PDF em C++
Abstract: Aprenda como criar formas circulares em um Gráfico PDF com Aspose.PDF for C++. Os exemplos definem cores de contorno e preenchimento e anexam um rótulo de texto a um círculo preenchido.
---

## Desenhar um círculo contornado

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicionar uma página.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 200 com uma borda verde.
1. Crie um [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) centralizado em (100, 100) com raio 40.
1. Defina sua cor de traço como GreenYellow e adicioná-lo a Shapes.
1. Adicione o [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aos parágrafos da página.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Desenhar um círculo preenchido com texto

1. Crie uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicionar uma página.
1. Crie uma [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 200 com uma borda verde.
1. Crie uma [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) e configurar seu traçado e preenchimento por meio da [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Atribuir uma [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contendo Circle à forma.
1. Adicione o círculo a Shapes.
1. Adicione o [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aos parágrafos da página.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
