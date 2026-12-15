---
title: Desenhar linhas PDF em C++
linktitle: Adicionar Linha
type: docs
weight: 40
url: /pt/cpp/add-line/
description: Desenhar uma linha pontilhada e diagonais que se estendem por toda a página, e inspecionar um exemplo de linha desativada utilizando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Estilizar Linhas PDF e Desenhar Diagonais em uma Página em C++
Abstract: Aprenda como configurar um padrão de linha pontilhada e desenhar diagonais em uma página PDF com Aspose.PDF for C++. O exemplo básico de linha fornecido também está incluído, com seus comandos de desenho deixados comentados.
---

## Linha básica: exemplo de código desativado

Criação da página e todas as instruções de desenho estão comentadas. O código ativo apenas cria um documento e chama Save(); ele não desenha uma linha nem adiciona explicitamente uma página.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Inspecione a página comentada, as instruções de construção de [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), e [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/).
1. Revisar as configurações de traço comentadas e a adição a Shapes.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Desenhar uma linha com um padrão de traço

As coordenadas da linha de origem se estendem além da largura declarada do gráfico. Revise as dimensões e o comportamento dos limites do gráfico ao adaptar este exemplo.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 100 por 400 e adicione-o aos parágrafos da página.
1. Crie um [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) de (100, 100) até (200, 100).
1. Defina a cor do traço como vermelha.
1. Defina DashArray como {0, 1, 0} e DashPhase como 1 por meio de [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Adicione a linha às Formas.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Desenhar duas diagonais em uma página

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Defina todas as margens da página como zero.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) com a largura e altura da página.
1. Leia as coordenadas dos cantos do retângulo da página.
1. Construir dois objetos [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) unindo cantos opostos.
1. Adicione ambas as linhas a Shapes.
1. Adicione o [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aos parágrafos da página.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
