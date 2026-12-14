---
title: Extraire les liens PDF en C++
linktitle: Extraire les liens
type: docs
weight: 30
url: /fr/cpp/extract-links/
description: Lire les emplacements des annotations de lien et extraire les URI de destinations web depuis la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire les rectangles de liens PDF et les destinations web en C++
Abstract: Insérer les objets LinkAnnotation sur la première page avec Aspose.PDF for C++. Un exemple affiche les emplacements des liens, tandis qu’un autre filtre les objets GoToURIAction et affiche leurs destinations web.
---

Ces exemples en lecture seule inspectent la première page et affichent les résultats. Ils ne scannent pas toutes les pages ni ne sauvegardent un PDF modifié.

Configurez le Aspose.PDF for C++ avant d’exécuter ces exemples. Les extraits conservent les instructions d’inclusion source, les paramètres de fonction, les coordonnées et les paramètres d’action, l’en-tête du projet runner étant omis.

## Lire les emplacements des annotations de lien

Inspectionner la page 1 et afficher l’index de page et le rectangle de chaque annotation de lien. Cet exemple n’extraît pas le texte visible du lien.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez les [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/). de la première page.
1. Filtrez par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) et convertir les objets correspondants en [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Imprimez l'index de la page et le rectangle provenant de chaque [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractLinkAnnotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            std::cout << "Page: " << linkAnnotation->get_PageIndex()
            << ", location: " << linkAnnotation->get_Rect()->ToString() << std::endl;
        }
    }
}
```

## Extraire les destinations web

Inspector les liens de la page 1 et n’imprimer que ceux dont l’action est GoToURIAction, en incluant chaque URI et l’index de page.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtrez les objets [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) de la première page pour [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Vérifiez et convertir l’action en [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. Affichez l'URI provenant de [get_URI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/get_uri/) et l'index de la page de lien.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHyperlinks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                std::cout << "Page " << linkAnnotation->get_PageIndex() << ", URI:" << action->get_URI() << std::endl;
            }
        }
    }
}
```
