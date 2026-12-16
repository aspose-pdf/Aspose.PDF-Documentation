---
title: Convertir PDF en feuilles de calcul en C++
linktitle: Convertir PDF en feuilles de calcul
type: docs
weight: 20
url: /fr/cpp/convert-pdf-to-excel/
description: Exporter des PDF vers XLSX, XLSM, CSV, ODS ou SpreadsheetML, et configurer les options de feuille de calcul et de colonnes.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en feuilles de calcul à l’aide de C++
Abstract: Choisir les formats de sortie de feuille de calcul à l’aide d’ExcelSaveOptions. Les variantes XLSX nécessitent une première colonne vide ou un nombre réduit de feuilles de calcul, tandis que les autres exemples permettent d’exporter vers XLSM, CSV, ODS et SpreadsheetML 2003.
---

Exporter des PDF vers XLSX, XLSM, CSV, ODS ou SpreadsheetML, et configurer les options de feuille de calcul et de colonnes.

Configurez l'Aspose.PDF for C++ avant d’exécuter ces fonctions. Passez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord les répertoires de sortie requis, le cas échéant. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas réutilisables par les autres exemples.

## Convertir PDF en XLSX

Sélectionnez ExcelSaveOptions::ExcelFormat::XLSX.

1. Ouvrez le fichier PDF d’entrée comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::XLSX` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsx(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	document->Save(outputFile, options);
}
}
```

## Insérer une première colonne vide

Définir InsertBlankColumnAtFirst sur true pour la sortie XLSX.

1. Ouvrez le PDF d’entrée comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::XLSX` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `InsertBlankColumnAtFirst` à `true` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxWithBlankColumn(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_InsertBlankColumnAtFirst(true);
	document->Save(outputFile, options);
}
}
```

## Minimiser le nombre de feuilles de calcul

Définissez MinimizeTheNumberOfWorksheets sur true pour la sortie XLSX. L’exemple demande moins de feuilles de calcul sans fusionner manuellement le contenu des feuilles de calcul.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::XLSX` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `MinimizeTheNumberOfWorksheets` à `true` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxSingleWorksheet(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_MinimizeTheNumberOfWorksheets(true);
	document->Save(outputFile, options);
}
}
```

## Convertir PDF en XLSM

Sélectionnez ExcelFormat::XLSM. Cet exemple n’ajoute pas de macros VBA.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::XLSM` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsm(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSM);
	document->Save(outputFile, options);
}
}
```

## Convertir PDF en CSV

Sélectionnez ExcelFormat::CSV pour enregistrer la sortie sous forme tabulaire.

1. Ouvrez l’entrée PDF comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::CSV` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToCsv(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::CSV);
		document->Save(outputFile, options);
	}
}
```

## Convertir le PDF en ODS

Sélectionnez ExcelFormat::ODS pour la sortie de feuille de calcul OpenDocument.

1. Ouvrez le fichier PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::ODS` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToOds(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::ODS);
		document->Save(outputFile, options);
	}
}
```

## Convertir PDF en SpreadsheetML

Sélectionnez ExcelFormat::XMLSpreadSheet2003 pour le format de feuille de calcul XML.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Définissez `Format` à `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003` dans [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), en passant le chemin de sortie et les options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSpreadsheetMl(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003);
		document->Save(outputFile, options);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
