---
title: Dessiner des ellipses PDF en C++
linktitle: Ajouter une ellipse
type: docs
weight: 60
url: /fr/cpp/add-ellipse/
description: Créer des ellipses délimitées et remplies avec une étiquette textuelle à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dessiner, remplir et étiqueter des formes elliptiques en PDF avec C++
Abstract: Découvrez comment ajouter des formes elliptiques et configurer leurs couleurs dans Aspose.PDF for C++. La page inclut un exemple d’ellipse délimitée avec une étiquette textuelle, des ellipses remplies superposées, ainsi qu’un exemple séparé de formatage de texte désactivé.
---

## Dessiner des ellipses et étiqueter une forme

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 par 400 avec une bordure verte.
1. Créez deux objets [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) à l’aide des positions et des dimensions fournies.
1. Configurez leurs couleurs de trait.
1. Attribuez à la première forme un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contenant Ellipse.
1. Ajoutez les deux formes au graphique.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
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

void AddEllipse(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(150, 100, 120, 60);
    ellipse1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    ellipse1->set_Text(MakeObject<TextFragment>(u"Ellipse"));
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(50, 50, 18, 300);
    ellipse2->get_GraphInfo()->set_Color(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Dessiner des ellipses remplies

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page.
1. Créez un [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) de 400 sur 400 avec une bordure verte.
1. Créez deux objets [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/).
1. Définissez leurs valeurs de couleur de remplissage (FillColor) sur GreenYellow et DarkRed.
1. Ajoutez les ellipses à Shapes.
1. Ajoutez le [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) aux paragraphes de la page.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateEllipseFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(100, 100, 120, 180);
    ellipse1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(200, 150, 180, 120);
    ellipse2->get_GraphInfo()->set_FillColor(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
