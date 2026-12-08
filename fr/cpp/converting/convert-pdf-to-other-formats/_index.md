---
title: Convertir PDF en d'autres formats de fichiers en C++
linktitle: Convertir PDF en d'autres formats
type: docs
weight: 90
url: /fr/cpp/convert-pdf-to-other-formats/
description: Exporter des PDF vers EPUB, TeX, texte, XPS, XML, Markdown et MobiXML.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en d'autres formats à l'aide de C++
Abstract: Exporter des PDF avec des options d'enregistrement spécifiques au format ou des valeurs SaveFormat. L'exemple texte traite uniquement la page 1, tandis que l'exemple XML attend une entrée PDF balisée.
---

Exporter des PDF vers EPUB, TeX, texte, XPS, XML, Markdown et MobiXML.

Configurez le Aspose.PDF for C++ avant d’exécuter ces fonctions. Fournissez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord les répertoires de sortie requis si nécessaire. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transmises aux autres exemples.

## Convertir PDF en EPUB

Utilisez SaveFormat::Epub avec les paramètres d’export EPUB par défaut du SDK.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez le [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) indiqué ci-dessous.
1. Exportez le document avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## Convertir PDF en TeX

Enregistrer le PDF avec TeXSaveOptions.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Exporter le texte de la première page

Utilisez TextDevice pour traiter uniquement la page 1 dans le flux de sortie. L’entrée doit contenir au moins une page ; cet exemple n’extrait pas de texte des pages suivantes.

1. Ouvrez le PDF d’entrée et créer un [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/).
1. Ouvrez le flux de sortie FileStream en mode création.
1. Passez les pages[1] et le flux à [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process(),, puis fermer le flux.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## Convertir PDF en XPS

Définissez XpsSaveOptions::UseEmbeddedTrueTypeFonts sur true avant la sauvegarde.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Définissez `UseEmbeddedTrueTypeFonts` à `true` dans [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## Convertir le PDF balisé en XML

Utilisez SaveFormat::Xml avec une entrée PDF balisée. Il s’agit d’un exemple d’export de document, et non d’un flux de travail OCR ni d’une cartographie arbitraire de schéma XML.

1. Ouvrez le PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez le [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) affiché ci-dessous.
1. Exportez le document avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## Convertir PDF en Markdown

Définissez ResourcesDirectoryName sur images et UseImageHtmlTag sur true dans MarkdownSaveOptions.

1. Ouvrez l’entrée PDF sous la forme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Définissez `ResourcesDirectoryName` à `u"images"` dans [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Définissez `UseImageHtmlTag` à `true` dans [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en transmettant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF en MobiXML

Utilisez SaveFormat::MobiXml pour exporter le contenu MobiXML.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez le [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) indiqué ci-dessous.
1. Exportez le document avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
