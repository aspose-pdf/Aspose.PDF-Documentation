---
title: Convertir les GIF, CDR et EMF rasterisés en PDF en C++
linktitle: Convertir des images supplémentaires en PDF
type: docs
weight: 65
url: /fr/cpp/convert-additional-images-to-pdf/
description: Créer des PDF à partir de fichiers GIF et CDR ou rasteriser des EMF vers PNG avant de les insérer sur une page PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter les GIF, CDR et EMF rasterisés vers PDF à l’aide de C++
Abstract: Placer un GIF à l’intérieur d’un rectangle de page fixe, charger un CDR avec des options dédiées, ou rasteriser un EMF en flux PNG avant de créer PDF. Ces exemples complètent le guide existant de conversion d’images.
---

Créer des PDF à partir de fichiers GIF et CDR ou rasteriser des EMF vers PNG avant de les insérer sur une page PDF.

Configurer le Aspose.PDF for C++ avant d’exécuter ces fonctions. Fournir un fichier d’entrée existant et un chemin de destination writable ; créer d’abord tous les répertoires de sortie requis. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transmises aux autres exemples.

Pour BMP, JPEG, PNG, placement EMF direct, DICOM, TIFF, CGM et SVG, voir [Convertir les images en PDF](/pdf/fr/cpp/convert-images-format-to-pdf/).

## Convertir le GIF en PDF

Placer le GIF sur une nouvelle page PDF à l’intérieur du rectangle fixe (0, 0, 595, 842). L’exemple ne parcourt pas les images de l’animation.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page.
1. Appelez [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) avec le chemin d’entrée et un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) couvrant (0, 0, 595, 842).
1. Enregistrez le PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## Convertir CDR en PDF

Charger le fichier CorelDRAW avec CdrLoadOptions et enregistrer le document résultant en PDF.

1. Créez [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).
1. Chargez `inputFile` dans une [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à l’aide des options de chargement.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Rasteriser l’EMF avant de créer PDF

Rendre l’EMF à l’aide de la bibliothèque de dessin C++, encoder le bitmap en PNG en mémoire, puis ajouter ce flux à une image PDF. Cette approche rasterise la source au lieu de conserver le contenu vectoriel.

1. Chargez l’EMF avec System::Drawing::Image::FromFile() et construire un bitmap.
1. Enregistrez le bitmap en PNG dans un MemoryStream, puis réinitialiser sa position à zéro.
1. Créez une PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et une [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/),, affecter le flux PNG à l’aide d’Image::set_ImageStream(), puis ajouter l’image à une nouvelle page.
1. Enregistrez la PDF tant que le flux image reste disponible.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## Guides de conversion connexes

- [PDF Conversion](/pdf/fr/cpp/converting/)
