---
title: Créer des liens PDF en C++
linktitle: Créer des liens
type: docs
weight: 10
url: /fr/cpp/create-links/
description: Créer des liens internes vers des pages, des liens PDF externes, des liens web et des liens d’ouverture de fichiers à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter des liens PDF avec les actions Page, URI et Launch en C++
Abstract: Créer des objets LinkAnnotation et assigner GoToAction, GoToRemoteAction, GoToURIAction ou LaunchAction à l’aide d’Aspose.PDF for C++++. Les exemples placent les liens sur la première page et configurant les couleurs ainsi que les styles de bordure sélectionnés.
---

Chaque exemple crée une annotation de lien sur la page 1. Le PDF d’entrée doit contenir au moins une page. Le lien interne cible la page 4 si elle est disponible, sinon la dernière page ; les cibles externes et les URLs sont conservées à partir de la source fournie.

Configurez le Aspose.PDF for C++ et créez le répertoire de sortie avant d’exécuter les exemples qui enregistrent un fichier. Les extraits conservent les inclusions source, les paramètres de fonction, les coordonnées et les paramètres d’action, l’en-tête du runner de projet étant omis.

## Créer un lien interne vers une page

Ajouter un lien vert sur la page 1 avec une bordure pointillée d’épaisseur 5. Sa destination est la page 4 si elle est disponible, sinon la dernière page.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) sur la page 1 avec le rectangle d’exemple.
1. Configurez son [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/), [Dash](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/dash/), et sa couleur.
1. Assignez un [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) ciblant la page 4 ou la dernière page disponible.
1. Ajoutez-le avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationGoToAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    auto border = MakeObject<Border>(link);
    border->set_Width(5);
    border->set_Dash(MakeObject<Dash>(1, 1));
    link->set_Border(border);
    link->set_Color(Color::get_Green());
    if (document->get_Pages()->get_Count() >= 4) {
        link->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(4)));
    } else {
        link->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(document->get_Pages()->get_Count())));
    }
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```

## Créer un lien PDF distant

Créez un lien vert dont l’action GoToRemoteAction cible la page 1 du fichier dont le nom est spécifié par inputFile. Le code source réutilise intentionnellement le chemin d’entrée comme cible externe.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) sur la page 1.
1. Définissez sa couleur et assigner un [GoToRemoteAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoremoteaction/) à l’aide de inputFile et de la page 1.
1. L’ajouter avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToRemoteAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationGoToRemoteAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    link->set_Color(Color::get_Green());
    link->set_Action(MakeObject<GoToRemoteAction>(inputFile, 1));
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```

## Créer un lien web

Ajouter un lien vert sur la page 1 ciblant https://docs.aspose.com/pdf/cpp/.. L’URL source est conservée.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) avec le rectangle d’exemple.
1. Assignez un [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/) avec l’URL source.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationGoToUriAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    link->set_Color(Color::get_Green());
    link->set_Action(MakeObject<GoToURIAction>(u"https://docs.aspose.com/pdf/python"));
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```

## Créer un lien de lancement de fichier

Ajouter un lien en pointillés verts sur la page 1 à l’aide de LaunchAction, avec inputFile comme cible de lancement. L’activation dépend du visualiseur PDF.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) et configurer son [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) et sa couleur.
1. Attribuer un [LaunchAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/launchaction/) contenant le document et le chemin du fichier d’entrée.
1. Ajoutez le lien à l’aide de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat à l’aide de [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/LaunchAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationLaunchAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    auto border = MakeObject<Border>(link);
    border->set_Width(5);
    border->set_Dash(MakeObject<Dash>(1, 1));
    link->set_Border(border);
    link->set_Color(Color::get_Green());
    link->set_Action(MakeObject<LaunchAction>(document, inputFile));
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```
