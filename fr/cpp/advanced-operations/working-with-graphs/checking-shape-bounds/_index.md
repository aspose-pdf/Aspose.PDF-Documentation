---
title: Inspect PDF shape bounds checking in C++
linktitle: Vérification des limites des formes
type: docs
weight: 70
url: /fr/cpp/checking-shape-bounds/
description: Examiner l’exemple fourni désactivé permettant de vérifier si une forme tient à l’intérieur de son graphique PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Examen de la validation des limites des formes graphiques en C++
Abstract: Inspecter comment la source fournie activerait la vérification des limites et attraperait une exception lors de l’ajout d’un rectangle avec Aspose.PDF for C++. Le workflow de vérification des limites est commenté et n’est pas exécuté par la fonction telle qu’ fournie.
---

## Vérification des limites : exemple de source désactivé

La création de page, la configuration du graphique et le contrôle des limites sont situés dans un bloc de commentaires. La fonction active n’effectue pas de contrôle des limites ni n’ajoute explicitement une page.

1. Créez une [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Inspecter la configuration commentée pour un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/). de 100x100
1. Examiner le dessin [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) positionné en x = -1.
1. Inspecter l’appel à UpdateBoundsCheckMode() avec ThrowExceptionIfDoesNotFit.
1. Examiner l’ajout de forme et le gestionnaire System::Exception.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
