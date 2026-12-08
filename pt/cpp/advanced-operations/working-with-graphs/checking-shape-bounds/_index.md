---
title: Inspecione a verificação dos limites da forma do PDF em C++
linktitle: Verificar os limites da forma
type: docs
weight: 70
url: /pt/cpp/checking-shape-bounds/
description: Revisar o exemplo fornecido desativado para verificar se uma forma se encaixa dentro de seu gráfico PDF usando o Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Revisar a validação dos limites da forma no gráfico em C++
Abstract: Inspecione como a fonte fornecida habilitaria a verificação dos limites e capturaria uma exceção ao adicionar um retângulo com o Aspose.PDF for C++. O fluxo de trabalho de verificação dos limites está comentado e não é executado pela função conforme fornecida.
---

## Verificação de limites: exemplo de código desativado

A criação da página, a configuração do gráfico e a verificação dos limites estão dentro de um comentário de bloco. A função ativa não realiza uma verificação de limites nem adiciona explicitamente uma página.

1. Crie uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Inspecione a configuração comentada para um [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/). de 100 por 100.
1. Revisar o [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) de desenho posicionado em x = -1
1. Inspecione a chamada para UpdateBoundsCheckMode() com ThrowExceptionIfDoesNotFit.
1. Revisar a adição da forma e o manipulador System::Exception.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
