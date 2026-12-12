---
title: Travailler avec des artefacts PDF en C++
linktitle: Travail avec les artefacts
type: docs
weight: 170
url: /fr/cpp/artifacts/
description: Ajouter, inspecter et supprimer des artefacts PDF en C++, notamment les arrière-plans, les filigranes, les en-têtes, les pieds de page et la numérotation Bates.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gérer les artefacts de page PDF en C++
Abstract: Choisir les guides de tâches pour l’ajout et la suppression d’artefacts PDF, la lecture des détails des filigranes et le comptage des sous-types d’artefacts de pagination. Les exemples utilisent les API native C++ pour les artefacts.
---

Les artefacts PDF représentent des éléments de page tels que les arrière-plans décoratifs, les en-têtes et pieds de page courants, ainsi que les filigranes. Dans un PDF structuré, les artefacts permettent de distinguer ces éléments du contenu significatif du document.

## Choisir un guide

### Ajouter des artefacts

- [Ajouter des fonds](/pdf/fr/cpp/add-backgrounds/)
- [Ajouter des filigranes](/pdf/fr/cpp/add-watermarks/)
- [Ajouter une numérotation de pages](/pdf/fr/cpp/add-bates-numbering/)
- [Ajouter des en-têtes et pieds de page](/pdf/fr/cpp/artifacts-header-footer/)

### Inspection des artefacts

- [Compter les artefacts paginés par sous-type](/pdf/fr/cpp/counting-artifacts/)
- [Extraire les détails du filigrane](/pdf/fr/cpp/extract-watermarks/)

### Suppression des artefacts

- [Supprimer les fonds](/pdf/fr/cpp/remove-backgrounds/)
- [Supprimer les filigranes](/pdf/fr/cpp/remove-watermarks/)
- [Supprimer la numérotation BATES](/pdf/fr/cpp/remove-bates-numbering/)
- [Supprimer les en-têtes et les pieds de page](/pdf/fr/cpp/remove-headers-footers/)

## Travailler avec l’API d’artefacts

Utiliser [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) pour accéder à un [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/). La classe de base [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) fournit des propriétés communes pour [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/), et [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Tâche | Propriétés et méthodes de l’API |
| --- | --- |
| Classer un artifact | Inspecter `get_Type()` et `get_Subtype()`. |
| Lire les détails du filigrane | Utiliser `get_Text()` et `get_Rectangle()`. |
| Configurer le texte | Utiliser `get_TextState()` ou `SetTextAndState()`. |
| Configurer l'emplacement | Définir l'alignement et les marges de l'objet. |
| Configurer l'apparence | Définir la rotation et l'opacité ; utiliser `set_IsBackground(true)` pour le placement derrière le contenu de la page. |
| Ajouter ou supprimer un objet | Appeler `ArtifactCollection::Add()` ou `Delete()`. |

La plupart des exemples traitent la première page. La numérotation BATES utilise la collection de pages du document ; les deux exemples d’addition en C++ ajoutent également deux pages vides. Les guides de suppression indiquent les classifications d’artefacts qu’ils suppriment.
