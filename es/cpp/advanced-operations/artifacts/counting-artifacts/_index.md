---
title: Contar los artefactos de paginación PDF en C++
linktitle: Contando artefactos
type: docs
weight: 40
url: /es/cpp/counting-artifacts/
description: Contar los artefactos de paginación de marca de agua, fondo, encabezado y pie de página en la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Contar los artefactos de paginación PDF por subtipo en C++
Abstract: Filtrar la colección de artefactos de la primera página a entradas de paginación y contar cuatro subtipos estándar. La función imprime cero para los subtipos ausentes y no modifica ni guarda el PDF.
---

Inspeccionar la colección de artefactos de la primera página y contar los subtipos Marca de agua, Fondo, Encabezado y Pie de página. Se omiten los demás tipos y subtipos de artefactos.

La entrada PDF debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida escribible para los ejemplos que guardan un PDF.

## Cuenta los artefactos de paginación por subtipo

Inicializa cuatro contadores, omite los artefactos cuyo tipo no sea Pagination, y aumenta el contador para cada subtipo reconocido. Imprime los recuentos sin guardar un PDF modificado.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itera a través de la colección [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) de la primera página.
1. Verifique [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) y omite los artefactos que no sean de Pagination.
1. Activar [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para contar marca de agua, fondo, encabezado y pie de página.
1. Imprima los cuatro contadores.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## Temas de artefactos relacionados

- [Extraer detalles de la marca de agua](/pdf/es/cpp/extract-watermarks/)
- [Eliminar marcas de agua](/pdf/es/cpp/remove-watermarks/)
- [Eliminar fondos](/pdf/es/cpp/remove-backgrounds/)
- [Eliminar encabezados y pies de página](/pdf/es/cpp/remove-headers-footers/)
- [Trabajar con PDF Artefactos](/pdf/es/cpp/artifacts/)
