---
title: Annotations de texte en C++
linktitle: Annotations de texte
type: docs
weight: 10
url: /fr/cpp/text-based-annotations/
description: Créer, inspecter et supprimer des annotations de texte libre, de mise en évidence, d’ordonnancement, de soulignement ondulé et de soulignement dans des fichiers PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer et extraire les balises de texte PDF en C++
Abstract: Créer, inspecter et supprimer des annotations de texte libre, de mise en évidence, d’ordonnancement, de soulignement ondulé et de soulignement avec Aspose.PDF for C++. Des exemples supplémentaires permettent de définir les points quadratiques de soulignement, d’extraire le texte balisé et les fragments, de filtrer les soulignements par titre, et de platiner un soulignement dans le contenu de la page.
---

Les exemples couvrent le texte libre et la mise en forme de texte sur la première page PDF, y compris les quadrilatères de soulignement, l'extraction de texte marqué, le filtrage par auteur et titre, ainsi que le planching.

Les extraits conservent les espaces de noms d’exemple et les fichiers inclus. Ils supposent que le Aspose.PDF for C++ est configuré. Les fonctions ouvrant un PDF existant utilisent généralement sa première page ; fournissez un PDF contenant le texte, les annotations ou les ressources multimédias attendus. Les coordonnées proviennent des fixtures fournies et doivent être ajustées pour d’autres documents.

## Ajouter des annotations libres

Créez une annotation en texte libre sur la page 1, configurez son titre, sa couleur et enregistrez le PDF mis à jour. Cet exemple configure l’apparence de l’annotation et son titre, mais ne définit pas le champ Contents.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [FreeTextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/freetextannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FreeTextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void FreeTextAnnotationAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto freeTextAnnotation = MakeObject<FreeTextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299, 713, 308, 720, true),
            MakeObject<DefaultAppearance>());
        freeTextAnnotation->set_Title(u"Aspose User");
        freeTextAnnotation->set_Color(Color::get_LightGreen());

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(freeTextAnnotation);
        document->Save(outputFile);
    }

}
```

## Obtenir des annotations en texte libre

Rechercher les annotations texte libre sur la première page et afficher leurs rectangles englobants.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) de la collection.
1. Filtrez les annotations à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Lisez les rectangles [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) correspondants et affichez-les.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations de texte libre

Collectez les annotations en texte libre sur la première page, puis supprimez les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première collection de pages [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Collectez les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

}
```

## Ajouter des annotations de surbrillance

Créer une annotation de surbrillance sur la page 1, et enregistrer le PDF mis à jour.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto highlightAnnotation = MakeObject<HighlightAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(300, 750, 320, 770, true));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(highlightAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations de surbrillance

Rechercher les annotations de surbrillance sur la première page et afficher leurs rectangles englobants.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page de la collection [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtrez les annotations à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Lisez les rectangles correspondants [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) et imprimez-les.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations de surlignage

Collecter les annotations mises en surbrillance sur la première page, puis supprimer les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) collection et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Collectez les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

}
```

## Ajouter des annotations ondulées

Créer une annotation ondulée sur la page 1, configurer son titre, sa couleur et enregistrer le PDF mis à jour.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [SquigglyAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squigglyannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SquigglyAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto squigglyAnnotation = MakeObject<SquigglyAnnotation>(
            page,
            MakeObject<Rectangle>(67, 317, 261, 459, true));
    squigglyAnnotation->set_Title(u"John Smith");
    squigglyAnnotation->set_Color(Color::get_Blue());

    page->get_Annotations()->Add(squigglyAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations soulignées

Rechercher les annotations ondulées sur la première page et afficher leurs rectangles de délimitation.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la collection de la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtrez les annotations à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Lisez les rectangles correspondants [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) et imprimez-les.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations en pointillés

Collectez les annotations ondulées sur la première page, puis supprimez les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) collection et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Collectez les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

}
```

## Ajouter des annotations de texte barré

Créez une annotation barrée sur la page 1, configurez son titre, son objet, ses indicateurs et sa couleur, puis enregistrez le PDF mis à jour.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    strikeoutAnnotation->set_Title(u"Aspose User");
    strikeoutAnnotation->set_Subject(u"Inserted text 1");
    strikeoutAnnotation->set_Flags(AnnotationFlags::Print);
    strikeoutAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(strikeoutAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations de retrait

Rechercher les annotations de rayure sur la première page et afficher leurs rectangles englobants.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la collection de la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtrez les annotations à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Lisez les rectangles correspondants [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) et imprimez-les.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations de suppression

Collecter les annotations de retrait sur la première page, puis supprimer les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page de la collection [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Collectez les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

}
```

## Ajouter des annotations de soulignement

Créer une annotation de soulignement sur la page 1, configurer son titre, son objet, ses indicateurs et sa couleur, puis enregistrer la PDF mise à jour.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline 1");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations de soulignement

Rechercher les annotations de soulignement sur la première page et imprimer leurs rectangles englobants.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la collection de la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtrez les annotations à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Lisez les rectangles correspondants [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) et imprimez-les.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations de soulignement

Collectez les annotations de soulignement sur la première page, puis supprimez les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page de la collection [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Collectez les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

}
```

## Supprimer les soulignements par titre

Collectez et supprimez uniquement les annotations de soulignement dont le titre est égal à « Aspose User ».

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtrez par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) et convertir les correspondances en [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Vérifiez le titre [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) et collectez les soulignements correspondants.
1. Supprimez les annotations collectées avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineByTitleDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<UnderlineAnnotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            if (ua->get_Title() == u"Aspose User") {
                toDelete.push_back(ua);
            }
        }
    }
    for (auto ua : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(ua);
    }
    document->Save(outputFile);
}

}
```

## Ajouter et aplatir une ligne de soulignement

Créez une soulignure bleue et aplatissez-la dans le contenu de la page. Une fois aplatie, elle n’est plus une annotation de soulignure modifiable.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez et configurer un [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Ajoutez-le avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Appelez [Annotation::Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/flatten/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineFlattenAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline to Flatten");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    underlineAnnotation->Flatten();

    document->Save(outputFile);
}

}
```

## Obtenir les fragments de texte soulignés

Récupérez les fragments de texte couverts par les annotations de soulignement sur la page 1 et affichez chaque fragment de texte.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Converter les annotations correspondantes en [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Appelez [GetMarkedTextFragments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtextfragments/) et lisez chaque [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void TextUnderlineMarkedFragmentsGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Underline) {
                auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
                for (auto fragment : ua->GetMarkedTextFragments()) {
                    std::cout << "Fragment text: " << fragment->get_Text() << std::endl;
                }
            }
        }
    }

}
```

## Obtenir le texte souligné

Filtrer les annotations de soulignement sur la page 1 et imprimer le texte couvert par chaque annotation.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtrez par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) et caster chaque correspondance en [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Appelez [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtext/) et imprimez le texte retourné.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineMarkedTextGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            std::cout << "Marked text: " << ua->GetMarkedText() << std::endl;
        }
    }
}

}
```

## Ajouter une soulignure avec des points quadratiques

Créer une soulignage imprimable bleue et définir explicitement quatre points de quad à partir du rectangle d'annotation.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) et configurez son titre, son sujet, son indicateur d’impression et sa couleur.
1. Définissez le quadrilatère via [TextMarkupAnnotation::set_QuadPoints()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/set_quadpoints/).
1. Ajoutez les objets d’annotation avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineWithQuadPointsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto rect = MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1), rect);
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline with Quad Points");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());
    underlineAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
            MakeObject<Point>(rect->get_LLX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_URY()),
            MakeObject<Point>(rect->get_LLX(), rect->get_URY())
    }));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

}
```
