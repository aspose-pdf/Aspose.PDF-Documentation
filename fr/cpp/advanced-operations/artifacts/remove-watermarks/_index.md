---
title: Supprimer les artefacts de filigrane PDF en C++
linktitle: Supprimer les filigranes
type: docs
weight: 90
url: /fr/cpp/remove-watermarks/
description: Supprimer uniquement les artefacts de pagination de filigrane à partir de la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les artefacts de pagination de filigrane PDF en C++
Abstract: Filtrer les artefacts de la première page selon le type « Pagination » et le sous-type « Watermark », puis supprimer les entrées correspondantes. Les filigranes représentés par du texte ordinaire, des images ou des annotations restent dans le document.
---

L’exemple supprime uniquement les artefacts de type « Pagination » et de sous-type « Watermark » sur la première page. Les filigranes visibles stockés sous forme de texte, d’images ou d’annotations de page ordinaires restent dans le PDF. Il ne scanne ni ne modifie pas les artefacts présents sur d’autres pages.

Le PDF d’entrée doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Supprimer les artefacts du filigrane

Vérifiez à la fois le type et le sous-type avant de supprimer chaque artefact correspondant de la première page. Une itération inverse permet d’éviter de sauter des entrées après suppression.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez la collection de pages [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) de la première page.
1. Itérer en arrière à partir de [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) jusqu’à l’index 1.
1. Vérifiez [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) pour la pagination et [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) pour le filigrane.
1. Supprimez les correspondances avec [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Sujets d’artefacts associés

- [Ajouter des filigranes](/pdf/fr/cpp/add-watermarks/)
- [Extraire les détails du filigrane](/pdf/fr/cpp/extract-watermarks/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
