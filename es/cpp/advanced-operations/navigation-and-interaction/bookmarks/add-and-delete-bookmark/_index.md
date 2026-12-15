---
title: Agregar y eliminar marcadores PDF en C++
linktitle: Agregar y eliminar un marcador
type: docs
weight: 10
url: /es/cpp/add-and-delete-bookmark/
description: Crear marcadores y jerarquías de esquema padre‑hijo y eliminar uno o todos los marcadores usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear y eliminar jerarquías de marcadores PDF en C++
Abstract: Utilice OutlineItemCollection y OutlineCollection para agregar y eliminar marcadores PDF. Los ejemplos crean un destino de página, construyen una jerarquía padre-hijo y eliminan marcadores por título o eliminan todo el árbol de esquema.
---

Los marcadores PDF son entradas en el árbol de esquema de un documento. Estos ejemplos añaden un marcador que apunta a la página 1, construyen una jerarquía padre-hijo y eliminan entradas del esquema.

Configure el SDK de Aspose.PDF for C++ y cree el directorio de salida antes de ejecutar los ejemplos que guardan un archivo. Los fragmentos conservan los includes de origen, los parámetros de función, las coordenadas y la configuración de acciones, omitiendo el encabezado del ejecutor del proyecto.

## Agregar un marcador

Crear un marcador Test Outline en negrita y cursiva que apunte a la página 1.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) en el árbol del esquema del documento.
1. Establezca su título, la bandera de cursiva y la bandera de negrita.
1. Asigne un [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) dirigido a la página 1.
1. Agregue el elemento con [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Test Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);
    pdfOutline->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(1)));

    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## Agregar un marcador hijo

Crear contorno principal con un contorno hijo anidado, ambos en negrita y cursiva. Este ejemplo construye la jerarquía sin asignar un destino o acción a ninguno de los elementos.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree objetos [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) padre y hijo.
1. Establezca sus títulos y estilos de texto.
1. Agregue el hijo al padre con [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/).
1. Agregue el padre al documento [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddChildBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Parent Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);

    auto pdfChildOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfChildOutline->set_Title(u"Child Outline");
    pdfChildOutline->set_Italic(true);
    pdfChildOutline->set_Bold(true);

    pdfOutline->Add(pdfChildOutline);
    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## Eliminar un marcador por título

Elimina la entrada del esquema llamada Child Outline usando la sobrecarga basada en el título.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga el documento [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. Llame a [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) con Child Outline.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete(u"Child Outline");
    document->Save(outputFile);
}
```

## Eliminar todos los marcadores

Eliminar las entradas del esquema del documento con la sobrecarga Delete() sin argumentos.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) en la colección del esquema del documento.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete();
    document->Save(outputFile);
}
```
