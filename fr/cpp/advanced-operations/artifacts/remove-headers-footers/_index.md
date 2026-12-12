---
title: Supprimer les artefacts d’en-tête et de pied de page PDF en C++
linktitle: Supprimer les en-têtes et les pied de page
type: docs
weight: 110
url: /fr/cpp/remove-headers-footers/
description: Supprimer les artefacts de pagination d’en-tête et de pied de page de la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les artefacts de pagination d’en-tête et de pied de page PDF en C++
Abstract: Supprimer les artefacts de première page classifiés comme Pagination avec un sous-type En-tête ou Pied de page. L’exemple préserve les autres classifications d’artefacts ainsi que le contenu ordinaire de la page.
---

L’exemple ne traite que la page 1 et supprime les artefacts de pagination ayant le sous-type En-tête ou Pied de page. Le texte, les images ou les annotations qui ressemblent simplement à un en-tête ou un pied de page ne sont pas sélectionnés par ce filtre.

Le fichier PDF d'entrée doit contenir au moins une page. Configurez Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Supprimer les artefacts d'en-tête et de pied de page

Supprimer les artefacts de pagination à la fois d'en-tête et de pied de page de la première page. Les autres types et sous-types d'artefacts sont laissés dans la collection.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez la collection de la première page [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Itérer en arrière à partir de [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) jusqu'à l'index 1.
1. Vérifiez [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) pour la pagination et [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) pour l’en-tête ou le pied de page.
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


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Sujets connexes sur les artefacts

- [Ajouter des en-têtes et des pieds de page](/pdf/fr/cpp/artifacts-header-footer/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
