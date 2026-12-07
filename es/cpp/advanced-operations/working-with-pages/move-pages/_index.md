---
title: Mover páginas de PDF en C++
linktitle: Mover páginas
type: docs
weight: 80
url: /es/cpp/move-pages/
description: Mover páginas a un nuevo PDF o mover una página al final de su documento original usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transferir páginas de PDF y reordenar un documento en C++
Abstract: Aprenda cómo mover una o varias páginas a un nuevo PDF con Aspose.PDF for C++. Otro ejemplo mueve la segunda página al final de su documento original.
---

Mueva páginas a un nuevo PDF o mueva una página al final de su documento original usando Aspose.PDF for C++.

## Mueva una página a un nuevo documento

Proporcione rutas distintas para sourceOutputFile y outputFile. La entrada debe contener la página 2.

1. Abra la entrada PDF y cree un destino [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para copiar la página 2 al destino.
1. Llame a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) para eliminar la página 2 de la fuente.
1. Guarde la fuente y el destino modificados en rutas separadas con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## Mover varias páginas a un nuevo documento

Usa un PDF con al menos dos páginas y rutas de salida distintas.

1. Abra el PDF de entrada y crea un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destino.
1. Copie las páginas 1 y 2 en el destino usando [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde el destino con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Pase la matriz de páginas seleccionada a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) en la fuente.
1. Guarde la fuente modificada en sourceOutputFile con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## Mueve la página 2 al final

Este ejemplo mueve la página 2 al final; no acepta una posición de destino arbitraria.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Añada una copia de la página 2 usando [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Elimine la página 2 original con [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
