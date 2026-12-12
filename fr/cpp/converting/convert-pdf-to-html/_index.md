---
title: Convertir PDF en HTML en C++
linktitle: Convertir PDF en HTML
type: docs
weight: 30
url: /fr/cpp/convert-pdf-to-html/
description: Exporter des PDF en HTML et configurer les dossiers d’images, le fractionnement de pages, les graphiques SVG, les images de fond, les balises du corps, le texte et les couches.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en HTML à l’aide de C++
Abstract: Configurer HtmlSaveOptions pour le fractionnement de pages, les répertoires de ressources, les graphiques SVG compressés et les fonds de page en PNG. D’autres variantes permettent d’exporter uniquement les balises du corps, du texte transparent et les contenus marqués sous forme de couches.
---

Exporter des PDF en HTML et configurer les dossiers d’images, le fractionnement de pages, les graphiques SVG, les images de fond, les balises du corps, le texte et les couches.

Configurez la Aspose.PDF for C++ avant d’exécuter ces fonctions. Fournissez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord les répertoires de sortie nécessaires. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transférées aux autres exemples.

## Convertir PDF avec les options HTML par défaut

Créer des HtmlSaveOptions et enregistrer le document avec ses paramètres par défaut d’exportation HTML.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Choisir un dossier d’images

Définir SpecialFolderForAllImages sur un répertoire html_images à côté du fichier de sortie.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SpecialFolderForAllImages` sur le répertoire relatif à la sortie décrit ci-dessus dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForAllImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_images");
		document->Save(outputFile, options);
	}
}
```

## Choisir un dossier SVG

Définir SpecialFolderForSvgImages sur un répertoire html_svg à côté du fichier de sortie.

1. Ouvrez le fichier PDF d’entrée comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SpecialFolderForSvgImages` sur le répertoire relatif à la sortie décrit ci-dessus dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg");
		document->Save(outputFile, options);
	}
}
```

## Compresser les graphiques SVG

Définissez SpecialFolderForSvgImages à html_svg_compressed à côté du fichier de sortie et activez CompressSvgGraphicsIfAny.

1. Ouvrez l’PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `CompressSvgGraphicsIfAny` à `true` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SpecialFolderForSvgImages` sur le répertoire relatif à la sortie décrit ci-dessus dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlCompressedSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg_compressed");
		options->set_CompressSvgGraphicsIfAny(true);
		document->Save(outputFile, options);
	}
}
```

## Découper la sortie HTML par page

Activez SplitIntoPages pour produire une sortie HTML spécifique aux pages.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SplitIntoPages` à `true` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en transmettant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlSplitPages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## Utiliser des arrière-plans de page PNG pour les images raster

Définir RasterImagesSavingMode sur AsEmbeddedPartsOfPngPageBackground.

1. Ouvrez l’entrée PDF comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `RasterImagesSavingMode` à `HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlPngBackground(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->RasterImagesSavingMode = HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground;
		document->Save(outputFile, options);
	}
}
```

## Exporter le contenu du corps uniquement

Définissez HtmlMarkupGenerationMode sur WriteOnlyBodyContent et activez SplitIntoPages.

1. Ouvrez le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF en tant que.
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SplitIntoPages` à `true` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `HtmlMarkupGenerationMode` à `HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlBodyContent(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->HtmlMarkupGenerationMode = HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent;
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## Préserver le texte transparent

Activer SaveTransparentTexts et SaveShadowedTextsAsTransparentTexts.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SaveTransparentTexts` à `true` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `SaveShadowedTextsAsTransparentTexts` à `true` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlTransparentText(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SaveTransparentTexts = true;
		options->SaveShadowedTextsAsTransparentTexts = true;
		document->Save(outputFile, options);
	}
}
```

## Convertir le contenu marqué en calques

Activer ConvertMarkedContentToLayers pour l’export HTML.

1. Ouvrez le fichier [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF.
1. Créez [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Définissez `ConvertMarkedContentToLayers` à `true` dans [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlLayers(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_ConvertMarkedContentToLayers(true);
		document->Save(outputFile, options);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
