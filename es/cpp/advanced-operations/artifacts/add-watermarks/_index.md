---
title: Agregar artefactos de marca de agua PDF en C++
linktitle: Agregar marcas de agua
type: docs
weight: 30
url: /es/cpp/add-watermarks/
description: Agregar un artefacto de marca de agua de texto con estilo a la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Colocar un artefacto de marca de agua de texto con estilo en C++
Abstract: Crear un WatermarkArtifact centrado con texto Arial en negrita, una rotación de 60 grados y una opacidad de 0.2. El ejemplo en C++ lo coloca detrás del contenido de la primera página.
---

Utilizar `WatermarkArtifact` para agregar una marca de agua de texto a la página 1. El ejemplo usa Arial, así que haga esa fuente disponible para la aplicación.

El PDF de entrada debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida escribible para los ejemplos que guardan un PDF.

## Agregar una marca de agua de texto

Crear una WATERMARK centrada en Arial negrita de 72 puntos con texto BlueViolet, rotación de 60 grados y opacidad 0,2. IsBackground la coloca detrás del contenido de la página.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)..
1. Configure un [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) con Arial, tamaño, color y estilo negrita.
1. Cree un [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) y establecer su texto y estado con [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. Establezca la alineación horizontal y vertical en el [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Establezca rotación, opacidad y IsBackground en el [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Agregue el artefacto a la primera página con [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Guías de inspección y eliminación movidas

<a id="read-watermark-text-and-bounds"></a>

Ver [Extract Watermark Details](/pdf/es/cpp/extract-watermarks/) para esta operación.

<a id="delete-watermark-artifacts"></a>

Vea [Remove Watermarks](/pdf/es/cpp/remove-watermarks/) para esta operación.

## Temas de artefactos relacionados

- [Extract Watermark Details](/pdf/es/cpp/extract-watermarks/)
- [Remove Watermarks](/pdf/es/cpp/remove-watermarks/)
- [Trabaje con PDF Artefactos](/pdf/es/cpp/artifacts/)
