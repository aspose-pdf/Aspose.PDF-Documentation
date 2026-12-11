---
title: Extraer enlaces PDF en C++
linktitle: Extraer enlaces
type: docs
weight: 30
url: /es/cpp/extract-links/
description: Leer ubicaciones de anotaciones de enlaces y extraer URIs de destinos web de la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer rectángulos de enlace PDF y destinos web en C++
Abstract: Inspeccionar objetos LinkAnnotation en la primera página con Aspose.PDF for C++. Un ejemplo imprime ubicaciones de enlaces, mientras que otro filtra objetos GoToURIAction y muestra sus destinos web.
---

Estos ejemplos de solo lectura inspeccionan la primera página e imprimen resultados. No escanean todas las páginas ni guardan un PDF modificado.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estos ejemplos. Los fragmentos conservan los includes de origen, los parámetros de función, las coordenadas y la configuración de acciones, con el encabezado del ejecutor del proyecto omitido.

## Leer ubicaciones de anotaciones de enlace

Inspeccione la página 1 e imprima el índice de página y el rectángulo de cada anotación de enlace. Este ejemplo no extrae el texto visible del enlace.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere a través de la primera página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) y convierta los objetos coincidentes a [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Imprima el índice de página y el rectángulo de cada [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).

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

## Extraer destinos web

Inspecciona los enlaces de la página 1 e imprime solo aquellos cuya acción sea GoToURIAction, incluyendo cada URI y el índice de página.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtre la primera página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) en busca de objetos [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Verifique y convierte la acción a [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. Imprima el URI de [get_URI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/get_uri/) y el índice de la página de enlace.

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
