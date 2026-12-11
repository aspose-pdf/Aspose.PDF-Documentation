---
title: Tracer des courbes PDF en C++
linktitle: Ajouter une courbe
type: docs
weight: 30
url: /fr/cpp/add-curve/
description: Tracer des courbes délimitées et remplies à partir de tableaux de points à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des courbes PDF délimitées et remplies en C++
Abstract: Découvrez comment construire une courbe à partir du tableau de coordonnées fourni dans Aspose.PDF for C++. Des exemples distincts appliquent une couleur de contour ou une couleur de remplissage avant d’enregistrer le PDF.
---

## Tracer une courbe délimitée

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 sur 200 avec une bordure verte.
1. Construire un [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) à partir des huit valeurs de coordonnées fournies.
1. Définissez sa couleur de trait via [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) et l’ajouter à Shapes.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Dessiner une courbe remplie

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 x 200 avec une bordure verte.
1. Construire un [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) à partir du tableau de coordonnées fourni.
1. Définissez FillColor sur GreenYellow et ajouter la courbe à Shapes.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
