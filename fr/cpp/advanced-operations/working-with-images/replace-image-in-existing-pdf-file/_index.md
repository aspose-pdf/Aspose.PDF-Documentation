---
title: Remplacer les images dans PDF en C++
linktitle: Remplacer des images
type: docs
weight: 40
url: /fr/cpp/replace-image-in-existing-pdf-file/
description: Remplacer une ressource d’image ou le premier emplacement d’image détecté sur la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mettre à jour les ressources et emplacements d’images PDF en C++
Abstract: Découvrez comment remplacer la première ressource d’image ou le premier emplacement d’image détecté sur une page PDF à l’aide d’Aspose.PDF for C++++. Les deux exemples chargent un JPEG de remplacement à partir du répertoire d’entrée PDF et enregistrent le document mis à jour.
---

Remplacer une ressource d’image ou le premier emplacement d’image détecté sur la première page PDF à l’aide d’Aspose.PDF for C++++.

## Remplacer une ressource image

L'entrée doit contenir une ressource image à l'index 1 sur la page 1. Le remplacement d'une ressource peut affecter tous les placements qui utilisent cette ressource.

1. Ouvrez l'entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ouvrez sample_new.jpg à partir du répertoire PDF d'entrée.
1. Sélectionnez la première page [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) et appeler [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Fermez le flux d’image de remplacement.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## Remplacer le premier emplacement d’image détecté

Si aucun emplacement n’est trouvé, le PDF est enregistré sans remplacement. L’échantillon ouvre le fichier de remplacement avant de vérifier les emplacements.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ouvrez sample_new.jpg à partir du répertoire d’entrée PDF.
1. Se rendre à la page 1 avec [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Si un placement existe, appelez [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) sur le premier [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) avec le flux.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Fermez le flux d’image de remplacement.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
