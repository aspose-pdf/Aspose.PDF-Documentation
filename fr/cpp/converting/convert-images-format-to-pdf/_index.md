---
title: Convertir les formats d’image en PDF en C++
linktitle: Convertir des images en PDF
type: docs
weight: 60
url: /fr/cpp/convert-images-format-to-pdf/
description: Convertir des images BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM et SVG en PDF en C++ à l’aide de Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des PDF à partir d’images raster et vectorielles en C++
Abstract: Découvrez comment convertir des images BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM et SVG en PDF à l’aide d’Aspose.PDF for C++++. Les exemples utilisent le positionnement d’image ou des options de chargement spécifiques au format, et illustrent le dimensionnement des pages à partir d’une image JPEG ainsi que l’ajustement de la taille de page à partir d’une image SVG.
---

Convertissez des fichiers image en documents PDF à l’aide d’Aspose.PDF for C++++. Ces exemples placent des images sur des pages PDF ou chargent des formats vectoriels à l’aide d’options dédiées. Ils couvrent également l’ajustement de la taille de page pour les SVG ainsi que les dimensions de page dérivées d’un bitmap JPEG.

## Convertir BMP en PDF

Placer une image BMP sur une page d’un nouveau document PDF.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et définissez sa propriété File sur le chemin de l’image d’entrée.
1. Ajoutez l’image à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Convertir JPEG en PDF

Placez une image JPEG sur une page d’un nouveau document PDF.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et définissez sa propriété File sur le chemin de l’image d’entrée.
1. Ajoutez l’image à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Définir les dimensions de page PDF à partir d’un JPEG

Utilisez une image bitmap pour obtenir les dimensions du JPEG et configurer la taille de page et les marges de PDF.

La source ajoute le même objet image deux fois ; celui-ci est conservé ci-dessous plutôt que d’être corrigé silencieusement. Examinez la sortie si vous avez besoin d’un seul placement d’image. Les dimensions en pixels du bitmap sont assignées directement aux dimensions de la page PDF ; l’exemple ne calcule pas la taille de la page à partir du DPI de l’image.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Ouvrez le fichier image et créer un System::Drawing::Bitmap.
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et ajoutez-le à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Définissez la hauteur et la largeur de [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) à partir des dimensions du bitmap.
1. Définissez toutes les marges de page à zéro.
1. Ajoutez l’image à la collection de paragraphes à nouveau, comme indiqué dans la source fournie.
1. Enregistrez le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Convertir PNG en PDF

Placez une image PNG sur une page d’un nouveau document PDF.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et définissez sa propriété File sur le chemin de l’image d’entrée.
1. Ajoutez l'image à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## Convertir EMF en PDF

Placez une image EMF sur une page d’un nouveau document PDF.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et définissez sa propriété File sur le chemin de l’image d’entrée.
1. Ajoutez l’image à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Convertir le DICOM en PDF {#convert-dicom-to-pdf}

Placez une image DICOM sur une page d’un nouveau document PDF.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et définissez sa propriété Fichier sur le chemin DICOM.
1. Définissez FileType sur ImageFileType::Dicom.
1. Ajoutez l’image à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## Convertir TIFF en PDF via un flux

Charger une bitmap TIFF et transmettre ses données d’image à une image PDF via un flux mémoire.

Cet exemple crée une page PDF et n’itére pas sur les trames TIFF. Ce n’est pas un exemple d’export de chaque trame d’un fichier TIFF multipage.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Ouvrez le TIFF d'entrée comme un flux lisible et construire un System::Drawing::Bitmap.
1. Créez un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) et un System::IO::MemoryStream.
1. Enregistrez le bitmap dans le flux mémoire à l’aide du codage TIFF.
1. Définissez l’ImageStream de l’image et ajoutez-la à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## Convertir CGM en PDF

Chargez la source CGM avec des options spécifiques au format et enregistrez-la en tant que PDF.

1. Créez [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/).
1. Construire un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) avec le chemin du fichier d’entrée et les options de chargement.
1. Enregistrez le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir SVG en PDF {#convert-svg-to-pdf}

Charger la source SVG avec les options spécifiques au format et l’enregistrer en tant que PDF.

1. Créez [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Construire un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) avec le chemin du fichier d’entrée et les options de chargement.
1. Enregistrez le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir SVG avec ajustement de la taille de page

Activer le redimensionnement automatique de la page et sélectionner le moteur de conversion SVG utilisé par l’exemple fourni.

1. Créez [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Définissez AdjustPageSize sur true.
1. Définissez ConversionEngine sur SvgLoadOptions::ConversionEngines::NewEngine.
1. Construisez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à partir du chemin SVG et des options.
1. Sauvegarder le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
