---
title: Ajouter des artefacts d'en-tête et de pied de page PDF en C++
linktitle: Ajouter des en-têtes et des pieds de page
type: docs
weight: 70
url: /fr/cpp/artifacts-header-footer/
description: Ajouter des artefacts d'en-tête et de pied de page stylisés à la première page PDF en utilisant Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter du texte d'en-tête et de pied de page PDF centré en C++
Abstract: Utilisez HeaderArtifact et FooterArtifact pour ajouter du texte centré à la page 1. Les deux exemples utilisent Arial 14 points et du texte couleur marine.
---

Utilisez `HeaderArtifact` et `FooterArtifact` pour ajouter du texte continu en tant qu'artefacts de page. Chaque exemple ne modifie que la première page et nécessite qu'Arial soit disponible.

L'entrée PDF doit contenir au moins une page. Configurez le Aspose.PDF for C++ et utilisez un chemin de sortie inscriptible pour les exemples qui enregistrent un PDF.

## Ajouter un artefact d'en-tête

Ajouter le texte centré Sample Header à la première page.

1. Ouvrez l'entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)..
1. Créez un [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) et définir son texte.
1. Configurez son [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) avec Arial, taille 14, et texte navy.
1. Définissez l'alignement horizontal du [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) sur Centre.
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

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Ajouter un artefact de pied de page

Ajoutez le texte centré Sample Footer à la première page.

1. Ouvrez le fichier d'entrée PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) et définissez son texte.
1. Configurez son [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) avec Arial, taille 14, et texte bleu marine.
1. Définissez l'alignement horizontal du [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) sur Centré.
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

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Guides d'inspection et de retrait déplacés

<a id="delete-header-and-footer-artifacts"></a>

Voir [Supprimer les en-têtes et pieds de page](/pdf/fr/cpp/remove-headers-footers/) pour cette opération.

## Sujets d’artefacts connexes

- [Supprimer les en-têtes et pieds de page](/pdf/fr/cpp/remove-headers-footers/)
- [Travailler avec PDF Artifacts](/pdf/fr/cpp/artifacts/)
