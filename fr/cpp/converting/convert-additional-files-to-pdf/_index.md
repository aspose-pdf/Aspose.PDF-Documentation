---
title: Convertir OFD, EPS et PCL en PDF en C++
linktitle: Convertir OFD, EPS et PCL en PDF
type: docs
weight: 85
url: /fr/cpp/convert-additional-files-to-pdf/
description: Charger des fichiers OFD, EPS et PCL avec des options spécifiques au format et les enregistrer en tant que PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter OFD, EPS et PCL en PDF à l’aide de C++
Abstract: Utiliser des options de chargement dédiées pour les fichiers OFD et PCL, ou des options de chargement PostScript pour EPS. L’exemple PCL permet de supprimer les erreurs avant d’enregistrer le PDF.
---

Charger des fichiers OFD, EPS et PCL avec des options spécifiques au format et les enregistrer en tant que PDF.

Configuration du Aspose.PDF for C++ avant d’exécuter ces fonctions. Passer un fichier d’entrée existant et un chemin de destination accessible en écriture ; créer d’abord les répertoires de sortie requis si nécessaire. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transférables aux autres exemples.

Pour le texte, LaTeX, Markdown, PostScript, XPS et XML avec XSL-FO, voir [Convertir d’autres formats de fichiers en PDF](/pdf/fr/cpp/convert-other-files-to-pdf/).

## Convertir OFD en PDF

Utiliser OfdLoadOptions pour charger le document OFD.

1. Créez [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/).
1. Chargez `inputFile` dans une [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à l’aide des options de chargement.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Converter EPS en PDF

Utiliser PsLoadOptions pour charger le document Encapsulated PostScript.

1. Créez [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Chargez `inputFile` dans un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à l’aide des options de chargement.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Converter PCL en PDF

Définissez PclLoadOptions::SupressErrors sur true avant de charger le fichier PCL. L’exemple fourni supprime les erreurs de conversion PCL.

1. Créez [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Définissez `SupressErrors` sur `true` dans [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Chargez `inputFile` dans un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à l’aide des options de chargement.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
