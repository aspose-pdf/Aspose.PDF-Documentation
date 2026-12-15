---
title: Extraire des images à partir de PDF en C++
linktitle: Extraire des images à partir de PDF
type: docs
weight: 20
url: /fr/cpp/extract-images-from-the-pdf-file/
description: Enregistrer une ressource d’image intégrée à partir d’une page PDF au format JPEG à l’aide d’Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Enregistrer une image PDF intégrée au format JPEG en C++
Abstract: Découvrez comment accéder à la première ressource d’image de la première page du PDF à l’aide d’Aspose.PDF for C++. L’exemple enregistre cette XImage dans un flux de sortie au format JPEG.
---

Enregistrer une ressource d’image intégrée à partir d’une page PDF au format JPEG à l’aide d’Aspose.PDF for C++.

## Extraire la première image de la page 1

Exporter une image depuis la collection de ressources de la première page.

L'entrée doit comporter la page 1 et au moins une ressource image sur cette page. L'exemple n'itère pas sur toutes les images.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez la page 1 et récupérez sa première ressource [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Ouvrez un flux de sortie inscriptible.
1. Enregistrez l'image au format JPEG.
1. Fermez le flux.

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
