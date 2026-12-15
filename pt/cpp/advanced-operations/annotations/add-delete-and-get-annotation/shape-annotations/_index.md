---
title: Anotações de forma em C++
linktitle: Anotações de forma
type: docs
weight: 20
url: /pt/cpp/shape-annotations/
description: Adicionar, inspecionar e excluir anotações de quadrado, círculo, polígono, polilinha e linha em documentos PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Desenhar e Gerenciar Anotações de Forma PDF em C++
Abstract: Adicionar anotações de quadrado, círculo, polígono, polilinha e linha com Aspose.PDF for C++. Os exemplos configuram cores, preenchimentos, opacidade, bordas e pop-ups, e mostram como inspecionar a geometria das anotações e excluir anotações por tipo.
---

As anotações de forma marcam regiões e desenham formas de revisão na primeira página. Os exemplos criam quadrados, círculos, polígonos, polilinhas e linhas, e mostram como inspecionar e excluir cada tipo.

Os trechos mantêm os namespaces de exemplo e incluem arquivos. Eles assumem que o Aspose.PDF para o SDK C++ está configurado. As funções que abrem um PDF existente geralmente utilizam sua primeira página; forneça um PDF contendo o texto, anotações ou recursos de mídia esperados. As coordenadas são obtidas dos fixtures fornecidos e devem ser ajustadas para outros documentos.

## Adicionar anotações circulares

Crie uma anotação circular na página 1, configure seu título, cor, cor de preenchimento, opacidade, pop-up e salve o PDF atualizado.

1. Abra o input PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [CircleAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/circleannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o através de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Obter anotações circulares

Encontre anotações circulares na primeira página e imprima seus retângulos delimitadores.

1. Abra o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de entrada PDF.
1. Iterar pela primeira página da coleção [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Leia os retângulos correspondentes [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) e os imprima.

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

} // namespace WorkingWithAnnotations::Shape
```

## Excluir anotações circulares

Colete as anotações circulares na primeira página e, em seguida, exclua os objetos coletados. A coleção não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere pela primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) da coleção e filtre por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Reúna as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Adicionar anotações de linha

Crie uma anotação de linha na página 1, configure seu título, cor, estilo inicial, estilo final, largura, borda, pop-up e salve a PDF atualizada.

1. Abra o input PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o por meio de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Obter anotações de linha

Encontre anotações de linha na primeira página e imprima suas coordenadas inicial e final.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar através da primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) coleção.
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Converte cada correspondência para [LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/) e imprime seus pontos inicial e final.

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

} // namespace WorkingWithAnnotations::Shape
```

## Excluir anotações de linha

Coletar anotações de linha na primeira página e, em seguida, excluir os objetos coletados. A coleção não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar pela primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) coleção e filtrar por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Reúna as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Adicionar anotações de polígono

Crie uma anotação poligonal na página 1, configure seu título, cor, cor interna, opacidade e salve o PDF atualizado.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [PolygonAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/polygonannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o através de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Obter anotações poligonais

Encontrar anotações poligonais na primeira página e imprimir seus retângulos delimitadores.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Percorra a coleção da primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Leia os retângulos correspondentes [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) e os imprima.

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

} // namespace WorkingWithAnnotations::Shape
```

## Excluir anotações poligonais

Coletar anotações poligonais na primeira página e, em seguida, excluir os objetos coletados. A coleta não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere sobre a primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) da coleção e filtre por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Reúna as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Adicionar anotações de polilinha

Crie uma anotação de polilinha na página 1, configure seu título, cor e pop-up, e salve o PDF atualizado.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [PolylineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/polylineannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o por meio de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Obter anotações de polilinha

Encontrar anotações de polilinha na primeira página e imprimir seus retângulos delimitadores.

1. Abra o input PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere sobre a coleção da primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Leia os retângulos correspondentes [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) e imprima-os.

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

} // namespace WorkingWithAnnotations::Shape
```

## Excluir anotações de polilinha

Coletar anotações de polilinha na primeira página, depois excluir os objetos coletados. A coleção não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar pela primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) da coleção e filtrar por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Reúna as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Adicionar anotações quadradas

Crie uma anotação quadrada na página 1, configure seu título, cor, cor de preenchimento, opacidade e salve o PDF atualizado.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [SquareAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squareannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o através de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```

## Obter anotações quadradas

Encontre anotações quadradas na primeira página e imprima seus retângulos delimitadores.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere através da primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) coleção.
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Leia os retângulos correspondentes [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) e imprima-os.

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

} // namespace WorkingWithAnnotations::Shape
```

## Excluir anotações quadradas

Coletar anotações quadradas na primeira página e, em seguida, excluir os objetos coletados. A coleta não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere pela primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) coleção e filtre por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Reúna as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

} // namespace WorkingWithAnnotations::Shape
```
