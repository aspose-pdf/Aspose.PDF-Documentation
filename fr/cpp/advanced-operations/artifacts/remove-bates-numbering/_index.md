---
title: Supprimer la numérotation Bates PDF en C++
linktitle: Supprimer la numérotation Bates
type: docs
weight: 100
url: /fr/cpp/remove-bates-numbering/
description: Supprimer la numérotation Bates de la collection de pages du document à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les identifiants Bates des pages PDF en C++
Abstract: Transmettre toutes les pages du document à PageCollectionExtensions::DeleteBatesNumbering et enregistrer le résultat. L’opération cible la numérotation Bates plutôt qu’un texte de numérotation de page arbitraire.
---

Transmettre l’ensemble de la collection de pages du document à DeleteBatesNumbering(). Contrairement aux exemples d’artefacts de la première page, cette fonction traite la numérotation Bates sur l’ensemble du document.

Configuration de l'SDK et sélection d'un chemin de sortie inscriptible.

## Suppression de la numérotation Bates.

Suppression de la numérotation Bates via la méthode d'extension de la collection de pages.

1. Ouverture du PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Transmission des pages du document à [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).
1. Enregistrement du résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## Sujets d'artefacts associés

- [Ajouter une numérotation de Bates](/pdf/fr/cpp/add-bates-numbering/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
