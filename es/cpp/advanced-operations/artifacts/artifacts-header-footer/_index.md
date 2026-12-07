---
title: Agregar artefactos de encabezado y pie de página PDF en C++
linktitle: Agregar encabezados y pies de página
type: docs
weight: 70
url: /es/cpp/artifacts-header-footer/
description: Agregar artefactos de encabezado y pie de página con estilo a la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Agregar texto centrado de encabezado y pie de página PDF en C++
Abstract: Utilice HeaderArtifact y FooterArtifact para agregar texto centrado a la página 1. Ambos ejemplos usan Arial de 14 puntos y texto azul marino.
---

Utilice `HeaderArtifact` y `FooterArtifact` para agregar texto continuo como artefactos de página. Cada ejemplo modifica solo la primera página y requiere que Arial esté disponible.

El archivo de entrada PDF debe contener al menos una página. Configure el SDK de Aspose.PDF for C++ y use una ruta de salida con permiso de escritura para los ejemplos que guardan un PDF.

## Agregar un artefacto de encabezado

Agregar el texto centrado Sample Header a la primera página.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) y establecer su texto.
1. Configure su [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) con Arial, tamaño 14, y texto color azul marino.
1. Establezca la alineación horizontal de [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) a Centro.
1. Añada el artefacto a la primera página con [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Añadir un artefacto de pie de página

Añada el texto centrado Sample Footer a la primera página.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) y establece su texto.
1. Configure su [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) con Arial, tamaño 14, y texto azul marino.
1. Establezca la alineación horizontal del [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) a Centro.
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

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Guías de inspección y remoción movidas

<a id="delete-header-and-footer-artifacts"></a>

Consulte [Remove Headers and Footers](/pdf/es/cpp/remove-headers-footers/) para esta operación.

## Temas de artefactos relacionados

- [Eliminar encabezados y pies de página](/pdf/es/cpp/remove-headers-footers/)
- [Trabajar con PDF Artefactos](/pdf/es/cpp/artifacts/)
