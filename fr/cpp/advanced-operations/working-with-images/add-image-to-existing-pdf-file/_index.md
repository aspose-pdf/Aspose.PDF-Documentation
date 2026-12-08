---
title: Ajouter des images à PDF en C++
linktitle: Ajouter des images
type: docs
weight: 10
url: /fr/cpp/add-image-to-existing-pdf-file/
description: Créer des PDF contenant des images à l’aide d’un rectangle de page, d’opérateurs de dessin, de la compression Flate ou d’un texte alternatif avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Insérer des images dans de nouvelles pages PDF en C++
Abstract: Découvrez comment créer des pages PDF contenant des images avec Aspose.PDF for C++. Les exemples utilisent des rectangles de page, des opérateurs de dessin, la compression Flate et une tentative d’attribution d’un texte alternatif.
---

Créer des PDF contenant des images à l’aide d’un rectangle de page, d’opérateurs de dessin, de la compression Flate ou d’un texte alternatif avec Aspose.PDF for C++.

## Ajouter une image à une nouvelle page

Dans ces quatre exemples, inputFile est un fichier image et la sortie est un nouveau PDF.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page.
1. Définissez un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) avec les coordonnées (20, 730, 120, 830).
1. Appelez [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) sur le [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) avec le chemin de l’image d’entrée et le rectangle.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## Dessiner une image avec les opérateurs PDF

La matrice met l’image à l’échelle de la largeur de la page et la centre verticalement. Une image haute peut dépasser des limites de la page.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ouvrir le flux d’image d’entrée.
1. Ajoutez une page et définir sa taille à 842 par 595 points.
1. Ajoutez le flux à [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) et conserver le nom de ressource renvoyé.
1. Calculer la hauteur d’une image occupant toute la largeur de la page à partir du [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) rapport d’aspect en pixels.
1. Ajoutez les opérateurs [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/),, [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/),, [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), et [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) au contenu de la page.
1. Fermez le flux d’image.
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

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Ajouter une image avec compression Flate

La matrice carrée fixe peut modifier le rapport d’aspect affiché d’une image non carrée.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/),, ouvrir le flux d’image et ajouter une page.
1. Ajoutez l'image à [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) avec [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) défini sur Flate.
1. Ajoutez [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) et un [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) redimensionnant l'image à 600 par 600 points.
1. Dessinez la ressource nommée avec [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) et restaurer l’état graphique avec [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Fermez le flux d’image.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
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

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Ajouter un texte alternatif à une image

L’exemple tente de définir du texte alternatif et indique si l’opération a réussi. Il ne valide pas la conformité PDF/UA. Utilisez une version du SDK exposant TrySetAlternativeText().

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page de taille 842 par 595 points.
1. Appelez [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) sur la [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) en utilisant un rectangle couvrant la page.
1. Sélectionnez la première ressource [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) et appelez [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) avec la description et la page.
1. Affichez le drapeau de succès retourné.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
