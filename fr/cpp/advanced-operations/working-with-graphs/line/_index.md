---
title: Tracer des lignes PDF en C++
linktitle: Ajouter une ligne
type: docs
weight: 40
url: /fr/cpp/add-line/
description: Tracer une ligne en pointillés et des diagonales traversant toute la page, et inspecter un exemple de ligne désactivée à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Styliser les lignes PDF et tracer des diagonales sur une page en C++
Abstract: Découvrez comment configurer un motif de pointillés pour une ligne et tracer des diagonales sur une page PDF à l’aide d’Aspose.PDF for C++++. L’exemple de base de ligne fourni est également inclus, avec ses instructions de dessin laissées en commentaire.
---

## Ligne de base : exemple de source désactivé

La création de page et toutes les instructions de dessin sont commentées. Le code actif ne crée qu’un document et appelle Save(); il ne trace pas de ligne ni n’ajoute explicitement une page.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Examiner la page commentée, ainsi que les instructions de construction [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), et [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/).
1. Consulter les paramètres de tiret commentés et l’ajout à Shapes.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Tracer une ligne avec un motif de tiret

Les coordonnées de la ligne source dépassent la largeur déclarée du graphique. Vérifiez les dimensions du graphique et le comportement des limites lors de l'adaptation de cet exemple.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 100 sur 400 et ajoutez-le aux paragraphes de la page.
1. Créez un [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) allant de (100, 100) à (200, 100).
1. Définissez la couleur du trait sur rouge.
1. Définissez DashArray sur {0, 1, 0} et DashPhase sur 1 via [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Ajoutez la ligne aux formes.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Tracer deux diagonales à travers une page.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Définissez toutes les marges de page à zéro.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) avec la largeur et la hauteur de la page.
1. Lisez les coordonnées des coins du rectangle de la page.
1. Construire deux objets [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) reliant les coins opposés.
1. Ajoutez les deux lignes à Shapes.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
