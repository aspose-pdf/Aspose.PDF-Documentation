---
title: Inspeccionar la comprobación de límites de forma PDF en C++
linktitle: Comprobar límites de forma
type: docs
weight: 70
url: /es/cpp/checking-shape-bounds/
description: Revisar el ejemplo deshabilitado suministrado para comprobar si una forma cabe dentro de su gráfico PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Revisar la validación de límites de forma de gráfico en C++
Abstract: Inspeccionar cómo el código suministrado habilitaría la comprobación de límites y capturaría una excepción al añadir un rectángulo con Aspose.PDF for C++. El flujo de trabajo de comprobación de límites está comentado y no se ejecuta en la función tal como se suministra.
---

## Comprobación de límites: ejemplo de código deshabilitado

La creación de la página, la configuración del gráfico y la verificación de límites están dentro de un comentario de bloque. La función activa no realiza una verificación de límites ni agrega explícitamente una página.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Inspeccione la configuración comentada para un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/). de 100 × 100
1. Revise el dibujo [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) posicionado en x = -1.
1. Inspeccione la llamada a UpdateBoundsCheckMode() con ThrowExceptionIfDoesNotFit.
1. Revise la adición de la forma y el manejador System::Exception.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
