---
title: Compter les artefacts de pagination PDF en C++
linktitle: Comptage des artefacts
type: docs
weight: 40
url: /fr/cpp/counting-artifacts/
description: Compter les artefacts de pagination de filigrane, d'arrière-plan, d'en-tête et de pied de page sur la première page PDF en utilisant Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Compter les artefacts de pagination PDF par sous-type en C++
Abstract: Filtrer la collection d'artefacts de la première page pour ne conserver que les entrées de pagination et compter les quatre sous-types standard. La fonction affiche zéro pour les sous-types absents et ne modifie ni n'enregistre le PDF.
---

Inspecter la collection d'artefacts de la première page et compter les sous-types Filigrane, Arrière‑plan, En‑tête et Pied de page. Les autres types et sous‑types d'artefacts sont ignorés.

Le PDF d'entrée doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Compter les artefacts de pagination par sous-type

Initialiser quatre compteurs, ignorer les artefacts dont le type n'est pas Pagination, et incrémenter le compteur pour chaque sous-type reconnu. Afficher les compteurs sans enregistrer un PDF modifié.

1. Ouvrez le PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la collection de la première page [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Vérifiez [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) et ignorer les artefacts qui ne sont pas des artefacts de pagination.
1. Activez [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) pour compter la filigrane, l’arrière-plan, l’en-tête et le pied de page.
1. Affichez les quatre compteurs.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## Sujets associés à l’artéfact

- [Extraire les détails du filigrane](/pdf/fr/cpp/extract-watermarks/)
- [Supprimer les filigranes](/pdf/fr/cpp/remove-watermarks/)
- [Supprimer les arrière-plans](/pdf/fr/cpp/remove-backgrounds/)
- [Supprimer les en-têtes et les pieds de page](/pdf/fr/cpp/remove-headers-footers/)
- [Travailler avec les PDF ](/pdf/fr/cpp/artifacts/)
