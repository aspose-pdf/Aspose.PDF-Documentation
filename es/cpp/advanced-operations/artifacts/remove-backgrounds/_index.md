---
title: Eliminar artefactos de fondo PDF en C++
linktitle: Eliminar fondos
type: docs
weight: 80
url: /es/cpp/remove-backgrounds/
description: Eliminar artefactos de paginación de fondo de la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar artefactos de paginación de fondo en C++
Abstract: Eliminar artefactos clasificados como Paginación y Fondo de la página 1. El ejemplo itera hacia atrás a través de la colección de artefactos antes de guardar el documento.
---

El ejemplo procesa solo la primera página y elimina los artefactos cuyo Tipo es Paginación y Subtipo es Fondo. El contenido similar a fondo almacenado como texto ordinario de página, imágenes o anotaciones está fuera de este filtro.

La entrada PDF debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida escribible para los ejemplos que guardan un PDF.

## Eliminar artefactos de fondo

Eliminar los artefactos de paginación con el subtipo Background de la página 1. La iteración inversa evita omitir elementos cuando la colección se reduce.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga la primera página [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) colección.
1. Iterar hacia atrás de [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) al índice 1.
1. Consulte [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) para paginación y [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para fondo.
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


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Temas relacionados del artefacto

- [Agregar fondos](/pdf/es/cpp/add-backgrounds/)
- [Trabajar con artefactos PDF](/pdf/es/cpp/artifacts/)
