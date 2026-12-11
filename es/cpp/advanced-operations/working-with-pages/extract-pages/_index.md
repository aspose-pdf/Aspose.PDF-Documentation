---
title: Extraer PDF páginas en C++
linktitle: Extraer páginas
type: docs
weight: 60
url: /es/cpp/extract-pages/
description: Copiar páginas PDF seleccionadas en un nuevo documento manteniendo el archivo de entrada utilizando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copiar páginas PDF seleccionadas a documentos separados en C++
Abstract: Aprenda cómo extraer una o varias páginas PDF en un nuevo documento con Aspose.PDF for C++. Los ejemplos copian las páginas seleccionadas manteniendo el archivo de entrada.
---

Copiar páginas PDF seleccionadas en un nuevo documento manteniendo el archivo de entrada utilizando Aspose.PDF for C++.

## Extraer una sola página

El PDF de entrada debe contener la página 2. El documento fuente no se modifica.

1. Abra el PDF de entrada y cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de salida.
1. Llame a [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para copiar la página 2 al documento de salida.
1. Guarde la salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## Extraer varias páginas

La entrada PDF debe contener al menos tres páginas.

1. Abra la entrada PDF y cree una salida [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree una matriz que contenga los números de página 2 y 3.
1. Llame a [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para cada página seleccionada en el orden suministrado.
1. Guarde la salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
