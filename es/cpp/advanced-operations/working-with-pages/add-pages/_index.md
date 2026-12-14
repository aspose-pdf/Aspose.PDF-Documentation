---
title: Agregar páginas PDF en C++
linktitle: Agregar páginas
type: docs
weight: 10
url: /es/cpp/add-pages/
description: Agregar páginas en blanco, insertar una página en una posición específica o copiar una página desde otro PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Añadir, Insertar y Copiar páginas en PDFs en C++
Abstract: Aprenda cómo añadir una página en blanco PDF o insertar una en una posición especificada con Aspose.PDF for C++. Un ejemplo separado copia una página de otro documento PDF.
---

Agregar páginas en blanco, insertar una página en una posición específica, o copiar una página de otro PDF usando Aspose.PDF for C++.

## Añadir una página vacía al final

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) en el documento [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## Insertar una página en blanco

Utilice una entrada PDF con al menos una página.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) en [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) en la posición 2.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## Copiar una página de otro documento

La salida contiene una nueva página de texto seguida de la página copiada.

1. Cree una salida [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y abre la entrada PDF.
1. Añada una primera página con un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Llame a [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para añadir la página 1 de la entrada PDF.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
