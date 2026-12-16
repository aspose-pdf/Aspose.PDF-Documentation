---
title: Eliminar imágenes de PDF en C++
linktitle: Eliminar imágenes
type: docs
weight: 20
url: /es/cpp/delete-images-from-pdf-file/
description: Eliminar el primer recurso de imagen de la primera PDF página usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar un recurso de imagen incrustado de un PDF en C++
Abstract: Aprenda cómo eliminar un recurso de imagen de una página PDF con Aspose.PDF for C++. El ejemplo elimina la primera imagen de la primera página y guarda el documento modificado.
---

Eliminar el primer recurso de imagen de la primera página PDF usando Aspose.PDF for C++

## Eliminar el primer recurso de imagen

El PDF debe contener la página 1 y al menos un recurso de imagen en esa página. Este ejemplo no recorre todas las páginas o imágenes.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione la página 1 y recuperar su [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Llame a [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) en la colección de imágenes.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
