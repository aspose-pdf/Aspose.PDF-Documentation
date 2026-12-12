---
title: Dessiner des formes d’arc PDF en C++
linktitle: Ajouter un arc
type: docs
weight: 10
url: /fr/cpp/add-arc/
description: Dessiner des arcs colorés et construire un exemple d’arc rempli à l’intérieur des graphes PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des dessins d’arcs colorés et remplis dans PDF avec C++
Abstract: Apprendre à ajouter des formes d’arc à un graphique à l’aide d’Aspose.PDF for C++++. Les exemples configurent les couleurs de trait et combinent un arc à des segments de ligne pour obtenir un dessin rempli.
---

## Dessiner des arcs colorés

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 par 400 et donnez-lui un [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/). vert.
1. Créez trois objets [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) avec les centres, rayons et angles fournis.
1. Définissez une couleur de trait différente pour chaque arc [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)..
1. Ajoutez les arcs à la collection Shapes du graphique.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) à la collection de paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Créer le dessin de l’arc rempli

La source combine un arc et des segments de ligne ; la ligne fait partie du dessin rempli fourni.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400×400 avec une bordure verte.
1. Ajoutez un [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) centré en (100, 100), de rayon 95 et d’angles 0 et 90.
1. Définissez sa couleur de remplissage sur GreenYellow.
1. Ajoutez un [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) passant par les trois points fournis et définissez sa couleur de remplissage.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
