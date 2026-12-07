---
title: Agregar sellos de página PDF en C++
linktitle: Sellos de página
type: docs
weight: 130
url: /es/cpp/page-stamps-in-the-pdf-file/
description: Use la primera página de otro PDF como sello de fondo en la primera página de un PDF de destino con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Superponer una página de origen PDF como fondo en C++
Abstract: Aprenda cómo usar PdfPageStamp para superponer la primera página de otro PDF en la primera página del document\u0027s de destino con Aspose.PDF for C++. El sello utiliza el modo de fondo y agrega contenido de página sin insertar una nueva página.
---

Use la primera página de otro PDF como sello de fondo en la primera página de un PDF de destino con Aspose.PDF for C++.

## Estampar una página de otro PDF

Ambos PDFs deben contener al menos una página. Esto superpone el contenido de la página en lugar de añadir otra página al documento de destino.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) a partir de pageStampFile y el número de página de origen 1.
1. Habilita el modo en segundo plano.
1. Llame a [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) en la página objetivo 1.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
