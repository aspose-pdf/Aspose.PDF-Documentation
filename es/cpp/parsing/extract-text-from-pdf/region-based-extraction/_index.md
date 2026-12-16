---
title: Extracción de texto basada en regiones en C++
linktitle: Extracción basada en regiones
type: docs
weight: 20
url: /es/cpp/region-based-extraction/
description: Extraer texto de un rectángulo de página e inspeccionar el ejemplo de geometría de párrafo suministrado usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraer texto de PDF dentro de un rectángulo de página en C++
Abstract: Aprenda cómo restringir la extracción de texto de PDF a un rectángulo en una página seleccionada con Aspose.PDF for C++. Configure TextSearchOptions y LimitToPageBounds, luego use TextAbsorber para escribir el texto de la región en un archivo.
---

## Extraer texto de un rectángulo

Limita la extracción a una región proporcionada en una página seleccionada.

Proporcione un número de página válido y un rectángulo en el sistema de coordenadas de la página.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) y [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) usando el [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/). suministrado.
1. Habilite LimitToPageBounds y asigne las opciones de búsqueda.
1. Seleccione pageNumber y llame a Accept() con el absorber.
1. Escriba el texto extraído en el archivo de salida.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```

