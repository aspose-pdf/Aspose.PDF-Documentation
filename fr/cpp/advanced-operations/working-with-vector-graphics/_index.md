---
title: Travailler avec des graphismes vectoriels en C++
linktitle: Travailler avec des graphismes vectoriels
type: docs
weight: 110
url: /fr/cpp/working-with-vector-graphics/
description: Insérer, déplacer, supprimer et copier des graphismes vectoriels entre les pages PDF à l’aide de GraphicsAbsorber avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Insérer et modifier les éléments vectoriels PDF à l’aide de GraphicsAbsorber en C++
Abstract: Utiliser GraphicsAbsorber dans Aspose.PDF for C++ afin d’inspecter les éléments vectoriels et leurs opérateurs sur une page PDF. Les exemples déplacent des éléments, les suppriment à l’aide d’un filtre de position et copient des graphismes vers une nouvelle page à l’aide de méthodes individuelles ou fondées sur une collection.
---

Aspose.PDF for C++ fournit la classe [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) permettant d’inspecter et de modifier des vecteurs graphiques dans un PDF existant. Visitez une page pour obtenir ses éléments graphiques, puis inspectez leurs propriétés, modifiez leur position, supprimez-les ou copiez-les vers une autre page.

Les exemples ci-dessous opèrent sur la première page, donc l’entrée PDF doit contenir au moins une page. Chaque fonction accepte un chemin d’accès PDF en entrée ; les exemples qui modifient le document acceptent également un chemin d’accès PDF en sortie. Configurez le Aspose.PDF for C++ avant d’utiliser les extraits de code.

## Inspecter les graphismes vectoriels

GraphicsAbsorber lit les éléments graphiques de la page sélectionnée. Cet exemple imprime le numéro de la page source, la position et le nombre d’opérateurs de chaque élément. Il ne sauvegarde pas de PDF modifié ni n’exporte les graphismes vers un fichier séparé.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et appelez [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) sur la première page.
1. Parcourez [GraphicsAbsorber::get_Elements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/get_elements/).
1. Lisez la page source [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/), la position et les opérateurs, puis affichez les valeurs.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void UsingGraphicsAbsorber(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    for (auto element : graphicsAbsorber->get_Elements())
    {
        std::cout << "Page Number: " << element->get_SourcePage()->get_Number() << std::endl;
        std::cout << "Position: (" << element->get_Position()->get_X() << ", "
                  << element->get_Position()->get_Y() << ")" << std::endl;
        std::cout << "Number of Operators: " << element->get_Operators()->get_Count() << std::endl;
    }
}
```

## Déplacer des graphismes vectoriels

Déplacer chaque élément graphique extrait de la première page en ajoutant 150 à sa position X et en soustrayant 10 à sa position Y. L’exemple regroupe les modifications via l’absorbeur avant la sauvegarde.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez une [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et appeler [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) sur la première page.
1. Appelez [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) avant de modifier les éléments.
1. Lisez chaque position [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Définissez sa nouvelle position à l’aide de [set_Position()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/set_position/) et d’un [Point](https://reference.aspose.com/pdf/cpp/aspose.pdf/point/) contenant les coordonnées déplacées.
1. Appelez [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/) pour appliquer les mises à jour en attente.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void MoveGraphics(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        auto position = element->get_Position();
        element->set_Position(MakeObject<Point>(position->get_X() + 150, position->get_Y() - 10));
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

## Supprimer les graphiques vectoriels

### Supprimer les éléments individuels

Définir le rectangle (70, 248, 170, 252) et supprimer les éléments dont la Position vérifie Rectangle::Contains(position, false). Il s’agit d’un filtre basé sur la position ; il ne teste pas si l’ensemble du graphique est entièrement contenu dans le rectangle ou s’il l’intersecte.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et appelez [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) sur la première page.
1. Créez la cible [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Appelez [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) avant de modifier les éléments.
1. Vérifiez la position de chaque élément avec [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/).
1. Appelez [GraphicElement::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/remove/) sur les éléments correspondants.
1. Appelez [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/) pour appliquer les mises à jour en attente.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            element->Remove();
        }
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

### Supprimer une collection d’éléments

Utilisez le même filtre de position pour collecter d’abord les éléments correspondants, puis passez cette collection à Page::DeleteGraphics(). Cette version regroupe les mises à jour via la collection Contents de la page.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et appeler [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) sur la première page.
1. Créez un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) et un [GraphicElementCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelementcollection/). vide.
1. Utilisez [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/) pour tester la position de chaque élément et ajouter les éléments correspondants à la collection.
1. Appelez [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) sur la collection de pages Contenu.
1. Supprimez les éléments collectés avec [Page::DeleteGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/deletegraphics/).
1. Appelez [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) sur la collection de pages Contenu.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    auto removedElements = MakeObject<GraphicElementCollection>();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            removedElements->Add(element);
        }
    }
    page->get_Contents()->SuppressUpdate();
    page->DeleteGraphics(removedElements);
    page->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

## Copier les graphismes vectoriels vers une autre page

### Ajouter des éléments individuellement

Ajouter une nouvelle page au même document et copier chaque élément graphique de la première page à l’aide de AddOnPage(). La nouvelle page n’est pas nécessairement la page 2 si le document d’entrée contient déjà plusieurs pages. L’exemple copie les éléments graphiques extraits plutôt que l’ensemble de la page source.

1. Ouvrez le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). d'entrée PDF.
1. Obtenez la première page et ajouter une page de destination avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et appelez [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) sur la première page.
1. Appelez [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) sur la collection Contenus de la page de destination.
1. Parcourez les éléments extraits et appeler [GraphicElement::AddOnPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/addonpage/) pour la page de destination.
1. Appelez [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) sur la collection Contenus de la page de destination.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        element->AddOnPage(page2);
    }
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

### Ajouter la collection d’éléments

Ajouter une nouvelle page et passer la collection d’éléments graphiques extraits à AddGraphics(). Cela fournit une alternative basée sur les collections à l’appel de AddOnPage() pour chaque élément.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajouter une page de destination avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et appelez [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) sur la première page.
1. Appelez [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) sur la collection Contenus de la page de destination.
1. Copiez la collection extraite avec [Page::AddGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addgraphics/).
1. Appelez [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) sur la collection Contenus de la page de destination.
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    page2->AddGraphics(graphicsAbsorber->get_Elements());
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```
