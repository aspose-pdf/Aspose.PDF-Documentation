---
title: Ajouter les artefacts de filigrane PDF en C++
linktitle: Ajouter des filigranes
type: docs
weight: 30
url: /fr/cpp/add-watermarks/
description: Ajouter un artefact de filigrane texte stylisé à la première page PDF en utilisant Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Placer un artefact de filigrane texte stylisé en C++
Abstract: Créer un WatermarkArtifact centré avec du texte Arial gras, une rotation de 60 degrés et une opacité de 0,2. L'exemple C++ le place derrière le contenu de la première page.
---

Utilisez `WatermarkArtifact` pour ajouter un filigrane texte à la page 1. L'exemple utilise Arial, donc rendez cette police disponible pour l'application.

Le fichier PDF d'entrée doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Ajouter une filigrane texte

Créer un FILIGRANE centré, en gras, police Arial taille 72, avec un texte de couleur BlueViolet, une rotation de 60 degrés et une opacité de 0,2. IsBackground le place derrière le contenu de la page.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Configurez un [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) avec la police Arial, la taille, la couleur et le style gras.
1. Créez un [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) et définir son texte et son état à l’aide de [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. Définissez l'alignement horizontal et vertical sur la [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Définissez la rotation, l'opacité et IsBackground sur la [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Ajoutez l'artefact à la première page avec [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Guides déplacés pour l'inspection et la suppression

<a id="read-watermark-text-and-bounds"></a>

Voir [Extraire les détails du filigrane](/pdf/fr/cpp/extract-watermarks/) pour cette opération.

<a id="delete-watermark-artifacts"></a>

Voir [Supprimer les filigranes](/pdf/fr/cpp/remove-watermarks/) pour cette opération.

## Sujets connexes sur les artefacts

- [Extraire les détails du filigrane](/pdf/fr/cpp/extract-watermarks/)
- [Supprimer les filigranes](/pdf/fr/cpp/remove-watermarks/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
