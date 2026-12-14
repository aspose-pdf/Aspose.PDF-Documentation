---
title: Anotaciones de marca de agua en C++
linktitle: Anotaciones de marca de agua
type: docs
weight: 70
url: /es/cpp/watermark-annotations/
description: Agregar una anotación de marca de agua de texto, inspeccionar su rectángulo y eliminar anotaciones de marca de agua de una página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear y administrar anotaciones de marca de agua de texto en C++
Abstract: Agregar una anotación de marca de agua de texto multilínea con Aspose.PDF for C++ y configurar su fuente, tamaño, color y opacidad. Los ejemplos también leen los rectángulos de anotaciones de marca de agua y eliminan las anotaciones de marca de agua de la primera página.
---

Crear una anotación de marca de agua que contenga tres líneas de texto, inspeccionar los rectángulos de la marca de agua o eliminar las anotaciones de marca de agua de la primera página. El ejemplo de creación utiliza Arial a 25 puntos con texto azul y una opacidad de 0.5.

Los fragmentos conservan los espacios de nombres de ejemplo y los archivos de inclusión. Suponen que el SDK de Aspose.PDF for C++ está configurado. Las funciones que abren un PDF existente generalmente utilizan su primera página; proporcione un PDF que contenga el texto esperado, anotaciones o recursos multimedia. Las coordenadas se toman de los fixtures suministrados y deben ajustarse para otros documentos.

## Agregar una anotación de marca de agua

Coloque una marca de agua azul de tres líneas en la página 1 usando Arial a 25 puntos y una opacidad de 0.5.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [WatermarkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/) con el rectángulo objetivo.
1. Añádelo con [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Configure [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) con la fuente, el tamaño y el color.
1. Establezca la opacidad y proporciona las líneas de texto con [SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/settextandstate/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WatermarkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto watermarkAnnotation = MakeObject<WatermarkAnnotation>(
            page,
            MakeObject<Rectangle>(100, 100, 400, 200, true));

    page->get_Annotations()->Add(watermarkAnnotation);

    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Color::get_Blue());
    textState->set_FontSize(25);
    textState->set_Font(FontRepository::FindFont(u"Arial"));

    watermarkAnnotation->set_Opacity(0.5);
    watermarkAnnotation->SetTextAndState(MakeArray<String>({u"HELLO", u"Line 1", u"Line 2"}), textState);

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```

## Obtener anotaciones de marca de agua

Encuentre anotaciones de marca de agua en la primera página e imprima sus rectángulos delimitadores.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través de la colección de la primera página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre las anotaciones usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/)..
1. Lea los rectángulos [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) coincidentes y mostrarlos.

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

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            std::cout << a->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Watermark
```

## Eliminar anotaciones de marca de agua

Recopile anotaciones de marca de agua en la primera página, luego elimine los objetos recopilados. La colección no se modifica durante la enumeración.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere a través de la colección [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) de la primera página y filtre por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recopile las anotaciones coincidentes antes de modificar la colección.
1. Elimine cada anotación recopilada con [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            toDelete.push_back(a);
        }
    }
    for (auto a : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(a);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```
