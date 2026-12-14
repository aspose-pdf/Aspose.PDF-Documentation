---
title: Supprimer les artifacts d’arrière-plan du PDF en C++
linktitle: Supprimer les arrière-plans
type: docs
weight: 80
url: /fr/cpp/remove-backgrounds/
description: Supprimer les artifacts de pagination d’arrière-plan de la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les artifacts de pagination d’arrière-plan en C++
Abstract: Supprimer les artifacts classés comme Pagination (Pagination) et Background (Arrière-plan) à partir de la page 1. L’exemple parcourt en sens inverse la collection d’artefacts avant d’enregistrer le document.
---

L’exemple traite uniquement la première page et supprime les artifacts dont le Type est Pagination et le Subtype est Background. Le contenu similaire à un arrière-plan stocké en tant que texte ordinaire, images ou annotations sur la page est hors du champ de cette过滤（filtration）.

Le PDF d'entrée doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Supprimer les artefacts d'arrière-plan

Supprimer les artefacts de pagination de type « Arrière-plan » à partir de la page 1. L'itération inverse permet d'éviter de sauter des éléments lorsque la collection diminue.

1. Ouvrez le PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez la première page de la collection [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Itérer en arrière à partir de [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) jusqu'à l'index 1.
1. Vérifiez [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) pour la pagination et [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) pour l’arrière-plan.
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

## Sujets connexes sur les artifacts liés

- [Ajouter des arrière-plans](/pdf/fr/cpp/add-backgrounds/)
- [Travailler avec des artifacts PDF](/pdf/fr/cpp/artifacts/)
