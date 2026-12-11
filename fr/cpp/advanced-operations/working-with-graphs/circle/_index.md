---
title: Dessiner des formes de cercle PDF en C++
linktitle: Ajouter un cercle
type: docs
weight: 20
url: /fr/cpp/add-circle/
description: Ajouter un cercle délimité ou un cercle plein contenant du texte à un graphique PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dessiner et étiqueter des cercles PDF pleins en C++
Abstract: Apprendre à créer des formes de cercle dans un graphique PDF à l’aide d’Aspose.PDF for C++++. Les exemples définissent les couleurs de délimitation et de remplissage, et attachent une étiquette textuelle à un cercle plein.
---

## Dessiner un cercle délimité

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 sur 200 avec une bordure verte.
1. Créez un [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) centré en (100, 100) et de rayon 40.
1. Définissez sa couleur de trait sur GreenYellow et l’ajouter à Shapes.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Dessiner un cercle rempli avec du texte

1. Créez une [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Créez une [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 sur 200 avec une bordure verte.
1. Créez une [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) et configurer son trait et sa remplissage via [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Assigner une [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contenant Circle à la forme.
1. Ajoutez le cercle à Shapes.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
