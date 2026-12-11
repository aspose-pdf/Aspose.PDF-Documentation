---
title: Supprimer des images dans PDF en C++
linktitle: Supprimer des images
type: docs
weight: 20
url: /fr/cpp/delete-images-from-pdf-file/
description: Supprimer la première ressource d’image de la première page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer une ressource d’image intégrée d’un PDF en C++
Abstract: Découvrez comment supprimer une ressource d’image d’une page PDF à l’aide d’Aspose.PDF for C++++. L’exemple supprime la première image de la première page et enregistre le document modifié.
---

Supprimer la première ressource d’image de la première page PDF à l’aide d’Aspose.PDF for C++++.

## Supprimer la première ressource image

Le PDF doit contenir la page 1 et au moins une ressource image sur cette page. Cet exemple ne parcourt pas chaque page ni chaque image.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez la page 1 et récupérer son [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Appelez [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) sur la collection d’images.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
