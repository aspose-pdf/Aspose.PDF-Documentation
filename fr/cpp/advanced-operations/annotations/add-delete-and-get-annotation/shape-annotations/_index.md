---
title: Annotations de forme en C++
linktitle: Annotations de forme
type: docs
weight: 20
url: /fr/cpp/shape-annotations/
description: Ajouter, inspecter et supprimer les annotations carré, cercle, polygone, polyligne et ligne dans les documents PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dessiner et gérer les annotations de forme PDF en C++
Abstract: Ajouter des annotations carré, cercle, polygone, polyligne et ligne avec Aspose.PDF for C++. Les exemples configurant les couleurs, les remplissages, l’opacité, les bordures et les fenêtres contextuelles, puis montrent comment inspecter la géométrie des annotations et supprimer les annotations par type.
---

Les annotations de forme marquent des régions et dessinent des formes d’analyse sur la première page. Les exemples créent des carrés, des cercles, des polygones, des polylignes et des lignes, et montrent comment inspecter et supprimer chaque type.

Les extraits conservent les espaces de noms d’exemple et incluent les fichiers. Ils supposent que le Aspose.PDF for C++ est configuré. Les fonctions qui ouvrent un PDF existant utilisent généralement sa première page ; fournissez un PDF contenant le texte, les annotations ou les ressources multimédia attendus. Les coordonnées sont prises à partir des fixtures fournis et doivent être ajustées pour d’autres documents.

## Ajouter des annotations circulaires

Créez une annotation circulaire sur la page 1, configurez son titre, sa couleur, sa couleur d’arrière-plan, son opacité, sa fenêtre contextuelle, et enregistrez le PDF mis à jour.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [CircleAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/circleannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CircleAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void CircleAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto circleAnnotation = MakeObject<CircleAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(270, 160, 483, 383, true));
    circleAnnotation->set_Title(u"John Smith");
    circleAnnotation->set_Color(Color::get_Red());
    circleAnnotation->set_InteriorColor(Color::get_MistyRose());
    circleAnnotation->set_Opacity(0.5);
    circleAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 316, 1021, 459, true)));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(circleAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations circulaires

Rechercher les annotations circulaires sur la première page et afficher leurs rectangles englobants.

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

namespace WorkingWithAnnotationsExamples::Shape {

void CircleAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Circle) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations circulaires

Collecter les annotations circulaires sur la première page, puis supprimer les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) de la collection et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recueillir les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Shape {

void CircleAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Circle) {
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

## Ajouter des annotations de ligne

Créez une annotation de type ligne sur la page 1, configurez son titre, sa couleur, son style de début, son style de fin, sa largeur, sa bordure, sa fenêtre contextuelle, et enregistrez le PDF mis à jour.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineEnding.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void LineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto lineAnnotation = MakeObject<LineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(550, 93, 562, 439, true),
            MakeObject<Point>(556, 99),
            MakeObject<Point>(556, 443));
    lineAnnotation->set_Title(u"John Smith");
    lineAnnotation->set_Color(Color::get_Red());
    lineAnnotation->set_StartingStyle(LineEnding::OpenArrow);
    lineAnnotation->set_EndingStyle(LineEnding::OpenArrow);

    auto border = MakeObject<Border>(lineAnnotation);
    border->set_Width(3);
    lineAnnotation->set_Border(border);

    auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 124, 1021, 266, true));
    lineAnnotation->set_Popup(popup);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(lineAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations de ligne

Rechercher les annotations de ligne sur la première page et afficher leurs coordonnées de début et de fin.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la collection de la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtrez les annotations à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Convertissez chaque correspondance en [LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/) et affichez ses points de début et de fin.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void LineAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Line) {
            auto la = ExplicitCast<LineAnnotation>(annotation);
            std::cout << "[" << la->get_Starting()->get_X() << "," << la->get_Starting()->get_Y()
        << "]-[" << la->get_Ending()->get_X() << "," << la->get_Ending()->get_Y() << "]" << std::endl;
        }
    }
}

}
```

## Supprimer les annotations de ligne

Collectez les annotations de ligne sur la première page, puis supprimez les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) de la collection et filtrer selon [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recueillir les annotations correspondantes avant de modifier la collection.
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

namespace WorkingWithAnnotationsExamples::Shape {

void LineAnnotationsDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : page->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Line) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        page->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

}
```

## Ajouter des annotations polygonales

Créer une annotation polygonale sur la page 1, configurer son titre, sa couleur, sa couleur d’intérieur, son opacité, et enregistrer le PDF mis à jour.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créer un [PolygonAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/polygonannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PolygonAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void PolygonAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto polygonAnnotation = MakeObject<PolygonAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(200, 300, 400, 400, true),
            MakeArray<SharedPtr<Point>>({
                    MakeObject<Point>(200, 300),
                    MakeObject<Point>(220, 300),
                    MakeObject<Point>(250, 330),
                    MakeObject<Point>(300, 304),
                    MakeObject<Point>(300, 400)
            }));
    polygonAnnotation->set_Title(u"John Smith");
    polygonAnnotation->set_Color(Color::get_Blue());
    polygonAnnotation->set_InteriorColor(Color::get_BlueViolet());
    polygonAnnotation->set_Opacity(0.25);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(polygonAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations de polygone

Trouvez les annotations polygonales sur la première page et imprimez leurs rectangles englobants.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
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

namespace WorkingWithAnnotationsExamples::Shape {

void PolygonAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Polygon) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations polygonales

Collecter les annotations polygonales sur la première page, puis supprimer les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première collection [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recueillir les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Shape {

void PolygonAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Polygon) {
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

## Ajouter des annotations polylignes

Créer une annotation polyligne sur la page 1, configurer son titre, sa couleur et sa fenêtre contextuelle, puis enregistrer le PDF mis à jour.

1. Ouvrez le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF d'entrée.
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créez un [PolylineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/polylineannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PolylineAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void PolylineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto polylineAnnotation = MakeObject<PolylineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(270, 193, 571, 383, true),
            MakeArray<SharedPtr<Point>>({
                    MakeObject<Point>(545, 150),
                    MakeObject<Point>(545, 190),
                    MakeObject<Point>(667, 190),
                    MakeObject<Point>(667, 110),
                    MakeObject<Point>(626, 111)
            }));
    polylineAnnotation->set_Title(u"John Smith");
    polylineAnnotation->set_Color(Color::get_Red());
    polylineAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 196, 1021, 338, true)));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(polylineAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations de polyligne

Rechercher les annotations polylignes sur la première page et afficher leurs rectangles de délimitation.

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

namespace WorkingWithAnnotationsExamples::Shape {

void PolylineAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::PolyLine) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations polyligne

Collecter les annotations polylignes sur la première page, puis supprimer les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez l’entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première collection de page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recueillir les annotations correspondantes avant de modifier la collection.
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

namespace WorkingWithAnnotationsExamples::Shape {

void PolylineAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::PolyLine) {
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

## Ajouter des annotations carrées

Créer une annotation carrée sur la page 1, configurer son titre, sa couleur, sa couleur d’arrière-plan, son opacité, et enregistrer le PDF mis à jour.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez le premier [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) et créer un [SquareAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squareannotation/) avec les coordonnées fournies.
1. Configurez les propriétés d’annotation illustrées dans l’exemple.
1. Ajoutez-le via [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SquareAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void SquareAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto squareAnnotation = MakeObject<SquareAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(60, 600, 250, 450, true));
    squareAnnotation->set_Title(u"John Smith");
    squareAnnotation->set_Color(Color::get_Blue());
    squareAnnotation->set_InteriorColor(Color::get_BlueViolet());
    squareAnnotation->set_Opacity(0.25);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(squareAnnotation);
    document->Save(outputFile);
}

}
```

## Obtenir les annotations carrées

Rechercher les annotations carrées sur la première page et afficher leurs rectangles englobants.

1. Ouvrez le fichier PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) collection.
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

namespace WorkingWithAnnotationsExamples::Shape {

void SquareAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Square) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

}
```

## Supprimer les annotations carrées

Collectez les annotations carrées sur la première page, puis supprimez les objets collectés. La collection n’est pas modifiée pendant l’énumération.

1. Ouvrez l’PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) de la collection et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recueillir les annotations correspondantes avant de modifier la collection.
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

namespace WorkingWithAnnotationsExamples::Shape {

void SquareAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Square) {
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
