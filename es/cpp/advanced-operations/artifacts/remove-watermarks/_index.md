---
title: Eliminar artefactos de marca de agua PDF en C++
linktitle: Eliminar marcas de agua
type: docs
weight: 90
url: /es/cpp/remove-watermarks/
description: Eliminar solo artefactos de paginación de marca de agua de la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar artefactos de paginación de marca de agua PDF en C++
Abstract: Filtrar los artefactos de la primera página por el tipo Pagination y el subtipo Watermark, luego eliminar las entradas coincidentes. Las marcas de agua representadas por texto ordinario, imágenes o anotaciones permanecen en el documento.
---

El ejemplo elimina solo los artefactos con el tipo Pagination y el subtipo Watermark en la primera página. Las marcas de agua visibles almacenadas como texto de página regular, imágenes o anotaciones permanecen en el PDF. No escanea ni modifica los artefactos en otras páginas.

La entrada PDF debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida escribible para los ejemplos que guardan un PDF.

## Eliminar artefactos de marca de agua

Compruebe tanto el Tipo como el Subtipo antes de eliminar cada artefacto coincidente de la primera página. La iteración inversa evita omitir entradas después de la eliminación.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga la colección [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) de la primera página.
1. Itere hacia atrás desde [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) hasta el índice 1.
1. Consulte [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) para Paginación y [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para Marca de agua.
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


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Temas de artefactos relacionados

- [Agregar marcas de agua](/pdf/es/cpp/add-watermarks/)
- [Extraer detalles de la marca de agua](/pdf/es/cpp/extract-watermarks/)
- [Trabajar con PDF Artefactos](/pdf/es/cpp/artifacts/)
