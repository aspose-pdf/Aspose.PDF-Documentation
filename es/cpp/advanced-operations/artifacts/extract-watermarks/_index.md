---
title: Extraer detalles de marca de agua PDF en C++
linktitle: Extraer detalles de marca de agua
type: docs
weight: 50
url: /es/cpp/extract-watermarks/
description: Leer el texto y el rectángulo de los artefactos de paginación de marca de agua en la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspeccionar PDF Texto de marca de agua y límites en C++
Abstract: Leer propiedades de artefactos de marca de agua en la primera página PDF. El ejemplo imprime texto y rectángulos delimitadores para los artefactos de paginación con el subtipo Marca de agua.
---

Este ejemplo inspecciona solo la página 1. Imprime las propiedades de los artefactos de marca de agua que coinciden en lugar de exportar imágenes de marca de agua o crear un PDF separado.

El PDF de entrada debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida con permisos de escritura para los ejemplos que guardan un PDF.

## Leer texto de marca de agua y límites

Imprimir texto y límites para los artefactos de paginación de la primera página que coincidan. El filtro selecciona solo el subtipo Watermark.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través de [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) en la primera página.
1. Filtre usando [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) y [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
1. Imprima [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) y [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## Temas relacionados de artefactos

- [Agregar marcas de agua](/pdf/es/cpp/add-watermarks/)
- [Eliminar marcas de agua](/pdf/es/cpp/remove-watermarks/)
- [Trabajar con PDF Artefactos](/pdf/es/cpp/artifacts/)
