---
title: Eliminar la numeración Bates de PDF en C++
linktitle: Eliminar la numeración Bates
type: docs
weight: 100
url: /es/cpp/remove-bates-numbering/
description: Eliminar la numeración Bates de la colección de páginas del documento usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar los identificadores Bates de páginas PDF en C++
Abstract: Pasar todas las páginas del documento a PageCollectionExtensions::DeleteBatesNumbering y guardar el resultado. La operación se dirige a la numeración Bates en lugar de texto de número de página arbitrario.
---

Pasar la colección completa de páginas del documento a DeleteBatesNumbering(). A diferencia de los ejemplos de artefactos de la primera página, esta función procesa la numeración Bates en todo el documento.

Configure el SDK y elija una ruta de salida escribible.

## Eliminar la numeración Bates.

Eliminar la numeración Bates mediante el método de extensión de colección de páginas.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pase las páginas del documento a [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## Temas relacionados de artefactos

- [Agregar numeración Bates](/pdf/es/cpp/add-bates-numbering/)
- [Trabajar con PDF artefactos](/pdf/es/cpp/artifacts/)
