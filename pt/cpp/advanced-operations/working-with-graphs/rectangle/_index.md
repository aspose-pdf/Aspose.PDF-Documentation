---
title: Desenhar retângulos PDF em C++
linktitle: Adicionar Retângulo
type: docs
weight: 50
url: /pt/cpp/add-rectangle/
description: Criar retângulos preenchidos, cores alfa, preenchimentos com gradiente e exemplos de empilhamento de gráficos usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Preencher Retângulos PDF e Controlar Transparência e Empilhamento em C++
Abstract: Saiba como estilizar desenhos de retângulos com cores sólidas, canal alfa e gradiente axial em Aspose.PDF for C++. Os exemplos também definem valores ZIndex de gráfico e mantêm um exemplo de retângulo de contorno desativado.
---

## Retângulo de contorno: exemplo de origem desativado

As instruções de desenho e de criação de página estão comentadas. Conforme fornecido, a função não desenha um retângulo nem adiciona explicitamente uma página.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Inspecione as instruções comentadas sobre página, texto, [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), e [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/).
1. Revise as chamadas comentadas para adição da borda do gráfico e da forma.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;
using namespace Aspose::Pdf::Text;

void AddRectangle(String outputFile)
{
    auto document = MakeObject<Document>();
    //auto page = document->get_Pages()->Add();
    //auto textFragment = MakeObject<TextFragment>(u"Rectangle");
    //page->get_Paragraphs()->Add(textFragment);

    //auto graph = MakeObject<Graph>(400.0, 300.0);
    //page->get_Paragraphs()->Add(graph);
    //graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    //auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(20, 20, 350, 250);
    //graph->get_Shapes()->Add(rectangle);
    //page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

## Desenhar um retângulo preenchido

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 400 e adicione-o à página.
1. Crie um [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) de desenho em (100, 100) com largura 200 e altura 120.
1. Defina seu FillColor como vermelho por meio de [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Adicione o retângulo a Shapes.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateRectangleFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 200, 120);
    rectangle->get_GraphInfo()->set_FillColor(Color::get_Red());
    graph->get_Shapes()->Add(rectangle);

    document->Save(outputFile);
}
```

## Usar cores de preenchimento com canal alfa

Os retângulos fornecidos se estendem além da largura declarada do gráfico. Tenha essa geometria em mente ao avaliar o desenho ou ao ativar verificações de limites.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicionar uma página.
1. Crie um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 100 por 400 e adicioná-lo à página.
1. Crie dois objetos de desenho [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) sobrepostos.
1. Use [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/)::FromArgb() com valores alfa 128 e 160 para seus preenchimentos.
1. Adicione ambos os retângulos às Formas.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateRectangleWithAlphaColorChannel(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 200, 120);
    rectangle->get_GraphInfo()->set_FillColor(Color::FromArgb(128, 244, 180, 0));
    graph->get_Shapes()->Add(rectangle);

    auto rectangle1 = MakeObject<Aspose::Pdf::Drawing::Rectangle>(200, 150, 200, 100);
    rectangle1->get_GraphInfo()->set_FillColor(Color::FromArgb(160, 120, 0, 120));
    graph->get_Shapes()->Add(rectangle1);

    document->Save(outputFile);
}
```

## Usar um preenchimento com gradiente axial

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicionar uma página.
1. Crie uma [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 por 400 e adicioná-la à página.
1. Crie um [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/). de desenho de 300 por 300.
1. Crie [GradientAxialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientaxialshading/) do vermelho para o azul e defina seus pontos inicial e final.
1. Atribua-o a um PatternColorSpace [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/) e use essa cor como FillColor.
1. Adicione o retângulo a Shapes.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientAxialShading.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddDrawingWithGradientFill(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(0, 0, 300, 300);
    auto gradientColor = MakeObject<Color>();
    auto gradientSettings = MakeObject<GradientAxialShading>(Color::get_Red(), Color::get_Blue());
    gradientSettings->set_Start(MakeObject<Point>(0, 0));
    gradientSettings->set_End(MakeObject<Point>(350, 350));
    gradientColor->set_PatternColorSpace(gradientSettings);
    rectangle->get_GraphInfo()->set_FillColor(gradientColor);
    graph->get_Shapes()->Add(rectangle);

    document->Save(outputFile);
}
```

## Controle a ordem de empilhamento do gráfico

ZIndex é definido no gráfico que contém cada retângulo, e não no retângulo em si.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Defina o tamanho da página como 375 por 300 e defina suas margens esquerda e superior como zero.
1. Use addRectangleToPage() para criar um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) separado para cada [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/).
1. Defina IsChangePosition como false e posicione cada gráfico com Left e Top.
1. Atribua os valores ZIndex 2, 1 e 0 aos gráficos vermelho, azul e verde, respectivamente.
1. Adicione cada gráfico aos parágrafos da página.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

static void addRectangleToPage(SharedPtr<Page> page, float x, float y, float width, float height,
                               SharedPtr<Color> color, int zIndex)
{
    auto graph = MakeObject<Graph>(static_cast<double>(width), static_cast<double>(height));
    graph->set_IsChangePosition(false);
    graph->set_Left(x);
    graph->set_Top(y);
    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(0, 0, width, height);
    rectangle->get_GraphInfo()->set_FillColor(color);
    rectangle->get_GraphInfo()->set_Color(color);
    graph->get_Shapes()->Add(rectangle);
    graph->set_ZIndex(zIndex);
    page->get_Paragraphs()->Add(graph);
}

void ControlZOrderOfRectangle(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(375, 300);
    page->get_PageInfo()->get_Margin()->set_Left(0);
    page->get_PageInfo()->get_Margin()->set_Top(0);

    addRectangleToPage(page, 50, 40, 60, 40, Color::get_Red(), 2);
    addRectangleToPage(page, 20, 20, 30, 30, Color::get_Blue(), 1);
    addRectangleToPage(page, 40, 40, 60, 30, Color::get_Green(), 0);

    document->Save(outputFile);
}
```
