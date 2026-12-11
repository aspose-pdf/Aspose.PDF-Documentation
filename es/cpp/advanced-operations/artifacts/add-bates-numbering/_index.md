---
title: Agregar numeración Bates a PDF en C++
linktitle: Agregar numeración Bates
type: docs
weight: 10
url: /es/cpp/add-bates-numbering/
description: Aplicar numeración Bates de seis dígitos mediante APIs directas o de paginación usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Aplicar identificadores Bates secuenciales a las páginas PDF en C++
Abstract: Configure un BatesNArtifact compartido y aplíquelo con AddBatesNumbering o AddPagination. Ambos ejemplos de C++ suministrados añaden dos páginas en blanco antes de numerar todas las páginas del documento.
---

La numeración Bates asigna identificadores secuenciales a las páginas. Ambos ejemplos de adición en C++ añaden dos páginas en blanco al documento de entrada antes de numerar toda la colección de páginas. Este comportamiento difiere de los ejemplos en Python, que numeran las páginas existentes.

El asistente compartido establece seis dígitos a partir de `000001`, sin prefijo ni sufijo, y ubicación en la parte inferior derecha. Guárdelo como `bates-artifact.h` junto a cualquiera de los ejemplos de adición. Configure el SDK y elija una ruta de salida con escritura.

## Configurar el artefacto Bates compartido

Guarde el siguiente asistente como bates-artifact.h junto a los ejemplos de adición. Configura seis dígitos comenzando en 1, todas las páginas hasta el final del documento, sin prefijo ni sufijo, alineación inferior derecha y márgenes explícitos.

1. Cree un [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Establezca su rango de páginas y subconjunto usando las propiedades [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Establezca el número de dígitos, el número inicial, el prefijo y el sufijo en el [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Configure la alineación y los márgenes mediante las propiedades [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## Añadir numeración Bates directamente

Agregue dos páginas en blanco y aplique el artefacto Bates compartido a las páginas del documento.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Adjuntar dos páginas con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Llame a CreateBatesArtifact() para obtener el [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/). configurado.
1. Aplicarlo con [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## Agregar numeración Bates a través de la paginación

Utilice el mismo asistente, pero pase el artefacto Bates en una colección de objetos PaginationArtifact a AddPagination().

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregue dos páginas con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Llame a CreateBatesArtifact() y agregue el resultado a una lista de objetos [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Llame a [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) para la colección de páginas del documento.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)..

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## Guías de inspección y eliminación movidas

<a id="delete-bates-numbering"></a>

Vea [Remove Bates Numbering](/pdf/es/cpp/remove-bates-numbering/) para esta operación.

## Temas de artefactos relacionados

- [Remove Bates Numbering](/pdf/es/cpp/remove-bates-numbering/)
- [Trabajar con PDF Artefactos](/pdf/es/cpp/artifacts/)
