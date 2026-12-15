---
title: Convertir PDF en images en C++
linktitle: Convertir PDF en images
type: docs
weight: 40
url: /fr/cpp/convert-pdf-to-images/
description: Rendre les pages PDF en fichiers BMP, GIF, JPEG, PNG ou TIFF multi-pages, et exporter des fichiers SVG.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en images à l’aide de C++
Abstract: Rendre chaque page PDF sous forme de fichiers d’images matricielles numérotées à 300 DPI, ou créer un seul fichier TIFF multi-page. Des exemples supplémentaires permettent de configurer une police de substitution PNG et d’exporter des SVG sans compression ZIP.
---

Rendre les pages PDF en fichiers BMP, GIF, JPEG, PNG ou TIFF multi-pages, et exporter des fichiers SVG.

Configurez le Aspose.PDF for C++ avant d’exécuter ces fonctions. Passez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord les répertoires de sortie requis si nécessaire. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transmises aux autres exemples.

## Rendre chaque page PDF en BMP

Rendre toutes les pages à 300 DPI à l’aide de BmpDevice. Le nom de chaque fichier inclut le numéro de page (commençant à 1) suivi de .bmp à la fin du nom de fichier de sortie ; transmettez un préfixe tel que output/page- au lieu d’un nom complet de fichier image.

1. Ouvrez le PDF et obtenez sa collection Pages.
1. Créez le périphérique image avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Parcourez de la page 1 jusqu’au nombre total de pages et créer un FileStream distinct pour chaque fichier de sortie numérotonné.
1. Appelez la méthode Process() de l’appareil pour la page actuelle, puis fermer le flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Rendre chaque page PDF en tant que GIF

Rendre toutes les pages à 300 DPI avec GifDevice. Le nom de chaque fichier ajoute le numéro de page (commençant à 1) suivi de .gif à outputFile ; passez un préfixe tel que output/page- plutôt qu’un nom de fichier image complet.

1. Ouvrez le PDF et obtenez sa collection Pages.
1. Créez le périphérique image avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Parcourez de la page 1 jusqu’au nombre total de pages et créer un FileStream distinct pour chaque fichier de sortie numérotonné.
1. Appelez la méthode Process() de l’appareil pour la page actuelle, puis fermer le flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Rendre chaque page PDF au format JPEG

Rendre toutes les pages à 300 DPI à l’aide de JpegDevice. Chaque nom de fichier ajoute le numéro de page (commençant à 1) et l’extension .jpeg à outputFile ; transmettez un préfixe tel que output/page- plutôt qu’un nom complet de fichier d’image.

1. Ouvrez le PDF et obtenez sa collection Pages.
1. Créez le dispositif image avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Parcourez de la page 1 jusqu’au nombre total de pages et créer un FileStream distinct pour chaque fichier de sortie numérotonné.
1. Appelez la méthode Process() de l’appareil pour la page actuelle, puis fermer le flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Rendre chaque page PDF en tant que PNG

Rendre toutes les pages à 300 DPI à l’aide de PngDevice. Le nom de chaque fichier ajoute le numéro de page (à partir de 1) suivi de .png à outputFile ; passez un préfixe tel que output/page- au lieu d’un nom complet de fichier image.

1. Ouvrez le PDF et obtenez sa collection Pages.
1. Créez le périphérique image avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Parcourez de la page 1 jusqu’au nombre total de pages et créer un FileStream distinct pour chaque fichier de sortie numérotonné.
1. Appelez la méthode Process() de l’appareil pour la page actuelle, puis fermer le flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Rendu PNG avec police de substitution

Rendre chaque page à 300 DPI après avoir défini RenderingOptions::DefaultFontName sur Arial. Vérifier qu’Arial est disponible. Les noms de sortie ajoutent le numéro de page et .png à outputFile.

1. Ouvrez le PDF et créez un [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Créez [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/),, définir DefaultFontName sur Arial, et affecter les options à l’appareil.
1. Parcourez toutes les pages, traiter chaque page dans son flux PNG numéroté, puis fermer le flux.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Exporter PDF en SVG

Désactiver CompressOutputToZipArchive et définir TreatTargetFileNameAsDirectory sur true. Passer un répertoire de destination en tant que outputFile ; cet exemple écrit une sortie SVG plutôt qu’une archive ZIP.

1. Ouvrez le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). en tant qu'PDF d'entrée.
1. Créez [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Définissez `CompressOutputToZipArchive` sur `false` dans [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Définissez `TreatTargetFileNameAsDirectory` à `true` dans [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en transmettant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## Rendre toutes les pages dans un seul fichier TIFF

Rendre les pages 1 à la page finale du document dans un seul fichier TIFF à 300 DPI. Utiliser la compression LZW, la profondeur de couleur par défaut et SkipBlankPages=false pour conserver les pages blanches.

1. Ouvrez le PDF et créez [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. Définissez la compression sur LZW, la profondeur sur la valeur par défaut et SkipBlankPages sur false.
1. Créez un [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) et les paramètres.
1. Traiter le document de la page 1 jusqu’au nombre de pages dans un seul flux de sortie, puis le fermer.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
