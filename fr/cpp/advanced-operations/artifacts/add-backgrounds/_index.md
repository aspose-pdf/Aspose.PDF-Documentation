---
title: Ajouter des arrière-plans PDF en C++
linktitle: Ajouter des arrière-plans
type: docs
weight: 20
url: /fr/cpp/add-backgrounds/
description: Ajouter des arrière-plans image ou en couleur unie à la première page PDF et configurer l’opacité de l’image à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des éléments graphiques d’arrière-plan PDF en C++
Abstract: Ajouter des objets BackgroundArtifact à la première page d’un PDF existant. Les exemples utilisent un flux d’image, définissent l’opacité de l’image à 0,5 ou appliquent une couleur d’arrière-plan DarkKhaki.
---

Utiliser `BackgroundArtifact` pour ajouter une image ou une couleur unie derrière le contenu de la page. Les trois exemples modifient la page 1. Maintenir le flux d’image en vie jusqu’à l’enregistrement du document.

Le PDF d'entrée doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Ajouter une image de fond

Ouvrir l’image en tant que flux et l’utiliser comme fond de la première page.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ouvrez imageFile en tant que flux de fichier.
1. Créez un [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. Assignez le flux avec [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).
1. Ajoutez l'artifact à la première page avec [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>

void AddBackgroundImageToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
    imageStream->Close();
}
```

## Définir l'opacité de l'image de fond

Ajoutez l'image de fond avec une opacité de 0,5.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ouvrez imageFile en tant que flux de fichiers et créer un [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. Définissez son image avec [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).
1. Définissez l’opacité à 0,5 avec [Artifact::set_Opacity()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/set_opacity/).
1. Ajoutez l’artifact à la première page avec [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>

#include <system/io/file.h>
#include <system/io/file_stream.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundImageWithOpacityToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    artifact->set_Opacity(0.5);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Ajouter une couleur de fond

Créer un fond DarkKhaki à l’aide d’une PDF couleur directement.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. Définissez DarkKhaki via [set_BackgroundColor()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundcolor/) à l’aide d’une [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Ajoutez l’artifact à la première page avec [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundColorToPdf(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundColor(Color::get_DarkKhaki());
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Guides de déplacement, d'inspection et de retrait

<a id="remove-background-artifacts"></a>

Voir [Supprimer les fonds](/pdf/fr/cpp/remove-backgrounds/) pour cette opération.

## Sujets associés aux artefacts

- [Supprimer les fonds](/pdf/fr/cpp/remove-backgrounds/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
