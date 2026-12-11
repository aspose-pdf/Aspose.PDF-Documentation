---
title: Crear documento PDF programáticamente
linktitle: Crear PDF
type: docs
weight: 10
url: /es/cpp/create-document/
description: Crear un documento PDF en C++, agregar una página y texto, y guardarlo usando Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Generar una página de PDF con texto en C++
Abstract: Aprenda cómo crear un documento PDF, agregar una página e insertar un TextFragment con Aspose.PDF for C++. El ejemplo guarda un documento de una sola página que contiene el texto ¡Hola Mundo!
---

Crear archivos PDF programáticamente para informes, facturas y otros documentos generados.

## Crear un PDF con texto

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). vacío.
1. Añada una página al documento con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) que contenga Hello World!.
1. Agregue el fragmento de texto a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
