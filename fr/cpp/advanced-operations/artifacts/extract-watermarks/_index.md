---
title: Extraire les détails du filigrane PDF en C++
linktitle: Extraire les détails du filigrane
type: docs
weight: 50
url: /fr/cpp/extract-watermarks/
description: Lire le texte et le rectangle des artefacts de pagination de filigrane sur la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Examiner le texte et les limites du filigrane PDF en C++
Abstract: Lire les propriétés de l’artefact de filigrane sur la première page PDF. L’exemple affiche le texte et les rectangles délimitant les artefacts de pagination ayant le sous-type Filigrane.
---

Cet exemple examine uniquement la page 1. Il affiche les propriétés des artefacts de filigrane correspondants plutôt que d’exporter des images de filigrane ou de créer un PDF séparé.

Le fichier PDF d'entrée doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Lire le texte et les limites du filigrane

Afficher le texte et les limites des artefacts de pagination correspondant à la première page. Le filtre sélectionne uniquement le sous-type Filigrane.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez les [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) sur la première page.
1. Filtrez à l’aide de [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) et [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
1. Imprimez [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) et [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## Sujets associés aux artefacts

- [Ajouter des filigranes](/pdf/fr/cpp/add-watermarks/)
- [Supprimer des filigranes](/pdf/fr/cpp/remove-watermarks/)
- [Travailler avec les artefacts PDF](/pdf/fr/cpp/artifacts/)
