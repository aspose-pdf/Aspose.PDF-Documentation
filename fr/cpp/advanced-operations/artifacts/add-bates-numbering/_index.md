---
title: Ajouter une numérotation Bates à PDF en C++
linktitle: Ajouter une numérotation Bates
type: docs
weight: 10
url: /fr/cpp/add-bates-numbering/
description: Appliquer une numérotation Bates à six chiffres via les API directes ou de pagination à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Appliquer des identifiants Bates séquentiels aux pages PDF en C++
Abstract: Configuration d’un objet BatesNArtifact partagé et application via AddBatesNumbering ou AddPagination. Les deux exemples C++ fournis insèrent deux pages vides avant la numérotation de l’ensemble des pages du document.
---

La numérotation Bates attribue des identifiants séquentiels aux pages. Les deux exemples C++ ajoutés insèrent deux pages vides dans le document d’entrée avant de numéroter l’ensemble de la collection de pages. Ce comportement diffère de celui des exemples Python, qui numérotent uniquement les pages existantes.

Le helper partagé définit six chiffres à partir de `000001`, sans préfixe ni suffixe, avec un positionnement en bas à droite. Enregistrez-le sous le nom `bates-artifact.h` à côté de l’un des exemples d’addition. Configurez le SDK et choisissez un chemin de sortie inscriptible.

## Configurer l’objet Bates partagé

Enregistrez le helper suivant sous le nom bates-artifact.h à côté des exemples d’addition. Il configure six chiffres à partir de 1, pour toutes les pages jusqu’à la fin du document, sans préfixe ni suffixe, avec une alignement en bas à droite et des marges explicites.

1. Créez un [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Définissez sa plage de pages et son sous-ensemble à l’aide des propriétés [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Définissez le nombre de chiffres, le nombre de départ, le préfixe et le suffixe sur [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Configurez l’alignement et les marges via les propriétés [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## Ajouter la numérotation Bates directement.

Ajouter deux pages vierges et appliquer l’élément partagé Bates à toutes les pages du document.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajouter deux pages avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Appelez CreateBatesArtifact() pour obtenir l’élément Bates configuré [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Appliquez-le avec [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## Ajouter une numérotation de type Bates via la pagination

Utilisez le même assistant, mais passez l’artefact Bates dans une collection d’objets PaginationArtifact à AddPagination().

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajoutez deux pages avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Appelez CreateBatesArtifact() et ajoutez le résultat à une liste d’objets [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Appelez [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) pour la collection de pages de document.
1. Enregistrez le résultat à l’aide de [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## Guides de contrôle et de suppression déplacés

<a id="delete-bates-numbering"></a>

Voir [Supprimer la numérotation Bates](/pdf/fr/cpp/remove-bates-numbering/) pour cette opération.

## Sujets liés aux artefacts

- [Supprimer la numérotation de Bates](/pdf/fr/cpp/remove-bates-numbering/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
