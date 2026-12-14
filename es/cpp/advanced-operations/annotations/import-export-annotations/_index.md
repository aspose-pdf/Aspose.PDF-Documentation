---
title: Importar y exportar anotaciones en C++
linktitle: Importar y Exportar Anotaciones
type: docs
weight: 80
url: /es/cpp/import-export-annotations/
description: Copiar anotaciones de la primera página de un PDF de origen a un nuevo documento PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transferir anotaciones de PDF entre documentos en C++
Abstract: Aprenda cómo copiar anotaciones de la primera página de un PDF existente a un nuevo documento PDF con Aspose.PDF for C++. El ejemplo crea una página de destino, agrega cada anotación de origen con AnnotationCollection::Add y guarda el resultado.
---

Aspose.PDF for C++ le permite transferir anotaciones entre documentos PDF a través de la colección de anotaciones de la página. El siguiente ejemplo copia anotaciones de la primera página de un PDF existente a una página en un documento nuevo.

## Copiar anotaciones de un PDF a otro

La función ImportExport acepta la ruta del PDF de origen y la ruta del PDF de salida. Crea una página de destino en blanco y copia las anotaciones de origen usando Add(annot, true). El argumento true indica que la anotación debe copiarse en lugar de moverse.

Este ejemplo transfiere sólo anotaciones. El texto de la página de origen, las imágenes y demás contenido de la página no se copian. El PDF de entrada debe contener al menos una página.

1. Abra el PDF de origen con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destino.
1. Añada un [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) al documento de destino con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Obtenga la primera página de origen a través de [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Itera a través de la colección de la página de origen [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Copie cada anotación a la página de destino con [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/), pasando true como argumento isCopy.
1. Guarde el PDF de destino con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
