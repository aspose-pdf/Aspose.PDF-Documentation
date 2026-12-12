---
title: Ajouter des tampons d’image à PDF en C++
linktitle: Tampons d’image
type: docs
weight: 100
url: /fr/cpp/image-stamps-in-pdf-page/
description: Ajouter des tampons d’image avec des paramètres de position, taille, rotation, opacité ou qualité, et ajouter une image de fond en boîte flottante à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Positionner et styliser les tampons d’image PDF en C++
Abstract: Découvrez comment configurer la position, les dimensions, la rotation, l’opacité et la qualité des tampons d’image à l’aide d’Aspose.PDF for C++++. Les exemples permettent également d’ajouter une image de fond via une boîte flottante.
---

Ajouter des tampons d’image avec des paramètres de position, taille, rotation, opacité ou qualité, et ajouter une image de fond en boîte flottante à l’aide d’Aspose.PDF for C++++.

## Ajouter un timbre d’image positionné

1. Ouvrez le fichier PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) à partir de imageFile.
1. Définissez le mode d’arrière-plan, la position, les dimensions, la rotation et l’opacité.
1. Appelez [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) sur la page 1.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Définir la qualité de l'timpression d'image

Le paramètre de faible qualité peut affecter l'apparence de l'image. Examinez la sortie enregistrée.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) à partir de imageFile.
1. Définissez la qualité à 10.
1. Appelez [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) sur la page 1.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Ajouter une image d’arrière-plan en boîte flottante

Cela ajoute une boîte flottante basée sur des paragraphes plutôt que d’appeler AddStamp().

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez la page 1 et créer une [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de taille 200 par 100.
1. Configurez la position, l’alignement, le texte et la bordure.
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et attribuez-le comme BackgroundImage.
1. Définissez la couleur d’arrière-plan et ajoutez la boîte aux paragraphes de la page.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
