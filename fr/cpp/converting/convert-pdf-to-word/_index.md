---
title: Convertir PDF en DOC et DOCX en C++
linktitle: Convertir PDF en Word
type: docs
weight: 10
url: /fr/cpp/convert-pdf-to-word/
description: Exporter des fichiers PDF au format DOC ou DOCX et configurer la reconnaissance textuelle, les fins de ligne, la reconnaissance des puces et la résolution d’image.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter des PDF vers Word à l’aide de C++
Abstract: Créer des fichiers DOC et DOCX à l'aide de DocSaveOptions. Des exemples séparés configurent la reconnaissance améliorée des flux, les retours de fin de ligne, la reconnaissance des puces et la résolution d'image à 300 DPI.
---

Exporter des fichiers PDF au format DOC ou DOCX et configurer la reconnaissance textuelle, les fins de ligne, la reconnaissance des puces et la résolution d’image.

Configurez la Aspose.PDF for C++ avant d’exécuter ces fonctions. Passez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord les répertoires de sortie requis si nécessaire. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transmises aux autres exemples.

## Convertir PDF en DOC

Sélectionnez DocSaveOptions::DocFormat::Doc pour la sortie Word DOC.

1. Ouvrez le fichier PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Format` sur `DocSaveOptions::DocFormat::Doc` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDoc(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::Doc);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF en DOCX

Sélectionnez DocSaveOptions::DocFormat::DocX pour une sortie au format DOCX.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Format` sur `DocSaveOptions::DocFormat::DocX` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		document->Save(outputFile, options);
	}
}
```

## Utiliser la reconnaissance améliorée de flux

Définir RecognitionMode::EnhancedFlow pour configurer la façon dont le convertisseur reconstruit le texte fluide.

1. Ouvrez l’PDF d’entrée comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Format` à `DocSaveOptions::DocFormat::DocX` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Mode` à `DocSaveOptions::RecognitionMode::EnhancedFlow` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxEnhancedFlow(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_Mode(DocSaveOptions::RecognitionMode::EnhancedFlow);
		document->Save(outputFile, options);
	}
}
```

## Ajouter des sauts de ligne à la fin des lignes

Définir AddReturnToLineEnd sur true lors de l’exportation DOCX.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Format` à `DocSaveOptions::DocFormat::DocX` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `AddReturnToLineEnd` sur `true` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithLineBreaks(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_AddReturnToLineEnd(true);
		document->Save(outputFile, options);
	}
}
```

## Reconnaître les puces

Activez RecognizeBullets pour la sortie DOCX.

1. Ouvrez l’entrée PDF sous [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Format` à `DocSaveOptions::DocFormat::DocX` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `RecognizeBullets` sur `true` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Sauvegardez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithBullets(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_RecognizeBullets(true);
		document->Save(outputFile, options);
	}
}
```

## Définir la résolution d’image DOCX

Définir ImageResolutionX et ImageResolutionY à 300 pour les images exportées.

1. Ouvrez l’entrée PDF comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `Format` à `DocSaveOptions::DocFormat::DocX` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `ImageResolutionX` à `300` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Définissez `ImageResolutionY` à `300` dans [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_ImageResolutionX(300);
		options->set_ImageResolutionY(300);
		document->Save(outputFile, options);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
