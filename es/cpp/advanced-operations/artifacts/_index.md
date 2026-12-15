---
title: Trabajar con artefactos PDF en C++
linktitle: Trabajando con artefactos
type: docs
weight: 170
url: /es/cpp/artifacts/
description: Agregar, inspeccionar y eliminar artefactos PDF en C++, incluidos fondos, marcas de agua, encabezados, pies de página y numeración Bates.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Administrar PDF artefactos de página en C++
Abstract: Elija guías de tareas para agregar y eliminar artefactos PDF, leer los detalles de las marcas de agua y contar subtipos de artefactos de paginación. Los ejemplos utilizan las API nativas de artefactos de C++.
---

Los artefactos PDF representan elementos de página como fondos decorativos, encabezados y pies de página continuos, y marcas de agua. En un PDF etiquetado, los artefactos distinguen estos elementos del contenido significativo del documento.

## Elige una guía

### Agregar artefactos

- [Agregar fondos](/pdf/es/cpp/add-backgrounds/)
- [Agregar marcas de agua](/pdf/es/cpp/add-watermarks/)
- [Agregar numeración Bates](/pdf/es/cpp/add-bates-numbering/)
- [Agregar encabezados y pies de página](/pdf/es/cpp/artifacts-header-footer/)

### Inspeccionar artefactos

- [Contar artefactos de paginación por subtipo](/pdf/es/cpp/counting-artifacts/)
- [Extraer detalles de la marca de agua](/pdf/es/cpp/extract-watermarks/)

### Eliminar artefactos

- [Eliminar fondos](/pdf/es/cpp/remove-backgrounds/)
- [Eliminar marcas de agua](/pdf/es/cpp/remove-watermarks/)
- [Eliminar numeración Bates](/pdf/es/cpp/remove-bates-numbering/)
- [Eliminar encabezados y pies de página](/pdf/es/cpp/remove-headers-footers/)

## Trabajar con la API de artefactos

Utilice [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) para acceder a un [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/).. La clase base [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) proporciona propiedades comunes para [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/), y [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Tarea | Propiedades y métodos de la API |
| --- | --- |
| Clasificar un artefacto | Inspeccionar `get_Type()` y `get_Subtype()`. |
| Leer detalles de la marca de agua | Usar `get_Text()` y `get_Rectangle()`. |
| Configurar texto | Usar `get_TextState()` o `SetTextAndState()`. |
| Configurar ubicación | Establecer alineación y márgenes del artefacto. |
| Configurar apariencia | Establecer rotación y opacidad; use `set_IsBackground(true)` para la ubicación detrás del contenido de la página. |
| Agregar o eliminar un artefacto | Llame a `ArtifactCollection::Add()` o `Delete()`. |

La mayoría de los ejemplos procesan la primera página. La numeración Bates utiliza la colección de páginas del documento; ambos ejemplos de adición en C++ también añaden dos páginas en blanco. Las guías de eliminación indican las clasificaciones de artefactos que eliminan.
