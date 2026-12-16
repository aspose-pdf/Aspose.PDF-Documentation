---
title: Eliminar páginas PDF en C++
linktitle: Eliminar páginas
type: docs
weight: 50
url: /es/cpp/delete-pages/
description: Eliminar una página o un conjunto seleccionado de páginas de un documento PDF utilizando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar una sola o varias páginas de PDFs en C++
Abstract: Aprenda cómo eliminar una página PDF o un conjunto seleccionado de páginas con Aspose.PDF for C++. Guarde el documento modificado después de eliminar las páginas especificadas.
---

Eliminar una página o un conjunto seleccionado de páginas de un documento PDF utilizando Aspose.PDF for C++

## Eliminar una sola página

El PDF de entrada debe contener la página 2.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) en [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para la página 2.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## Eliminar varias páginas

La entrada PDF debe contener al menos cuatro páginas.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un arreglo que contenga los números de página 2, 3 y 4.
1. Pase el arreglo a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) en [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
