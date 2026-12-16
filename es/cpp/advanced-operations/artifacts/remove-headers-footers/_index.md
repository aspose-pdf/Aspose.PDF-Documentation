---
title: Eliminar artefactos de encabezado y pie de página de PDF en C++
linktitle: Eliminar encabezados y pies de página
type: docs
weight: 110
url: /es/cpp/remove-headers-footers/
description: Eliminar los artefactos de paginación de encabezado y pie de página de la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar artefactos de paginación de encabezado y pie de página de PDF en C++
Abstract: Eliminar artefactos de la primera página clasificados como Pagination con subtipo Encabezado o Pie de página. El ejemplo conserva otras clasificaciones de artefactos y el contenido normal de la página.
---

El ejemplo procesa solo la página 1 y elimina artefactos de Pagination con el subtipo Encabezado o Pie de página. Texto, imágenes o anotaciones que simplemente parecen un encabezado o pie de página no son seleccionados por este filtro.

La entrada PDF debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida escribible para los ejemplos que guardan un PDF.

## Eliminar artefactos de encabezado y pie de página

Eliminar los artefactos de paginación de encabezado y pie de página de la primera página. Otros tipos y subtipos de artefactos se dejan en la colección.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga la colección de la primera página [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Iterar hacia atrás desde [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) hasta el índice 1.
1. Verifique [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) para paginación y [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para encabezado o pie de página.
1. Elimine coincidencias con [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Temas relacionados del artefacto

- [Agregar encabezados y pies de página](/pdf/es/cpp/artifacts-header-footer/)
- [Trabajar con PDF artefactos](/pdf/es/cpp/artifacts/)
