---
title: Convertir PDF en PowerPoint en C++
linktitle: Convertir PDF en PowerPoint
type: docs
weight: 50
url: /fr/cpp/convert-pdf-to-powerpoint/
description: Exporter des PDF vers PPTX avec les paramètres par défaut, des diapositives basées sur des images ou une résolution d’image configurée.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en PowerPoint à l’aide de C++
Abstract: Utiliser PptxSaveOptions pour exporter le contenu PDF vers PowerPoint. Comparer la sortie par défaut avec des diapositives basées sur des images et un paramètre séparé pour la résolution d’image.
---

Exporter des PDF vers PPTX avec les paramètres par défaut, des diapositives basées sur des images ou une résolution d’image configurée.

Configurer le Aspose.PDF for C++ avant d’exécuter ces fonctions. Passer un fichier d’entrée existant et un chemin de destination inscriptible ; créer d’abord les répertoires de sortie requis si nécessaire. Chaque fonction constitue un exemple autonome, et ses options ne sont pas transférées aux autres exemples.

## Convertir PDF en PPTX

Enregistrer le document à l’aide de PptxSaveOptions.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Exporter les diapositives sous forme d’images

Définir SlidesAsImages sur true pour exporter le contenu des diapositives en tant qu’images.

1. Ouvrez le fichier PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Définissez `SlidesAsImages` sur `true` dans [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxSlidesAsImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_SlidesAsImages(true);
		document->Save(outputFile, options);
	}
}
```

## Définir la résolution des images PPTX

Définissez ImageResolution à 300. Cette variante n’active pas SlidesAsImages.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Définissez `ImageResolution` à `300` dans [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_ImageResolution(300);
		document->Save(outputFile, options);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
