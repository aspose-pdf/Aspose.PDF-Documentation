---
title: Convertir PDF en PDF/X en C++
linktitle: Convertir PDF en PDF/X
type: docs
weight: 115
url: /fr/cpp/convert-pdf-to-pdfx/
description: Convertir des PDF en PDF/X-4 à l’aide d’options de conversion, d’une intention de sortie et d’un profil ICC facultatif.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en PDF/X à l’aide de C++
Abstract: Configurer la conversion PDF/X-4 avec une intention de sortie FOGRA39. L’exemple utilise un profil ICC si le fichier attendu se trouve à côté du PDF d’entrée.
---

Convertir des PDF en PDF/X-4 à l’aide d’options de conversion, d’une intention de sortie et d’un profil ICC facultatif.

Configurez le Aspose.PDF for C++ avant d’exécuter ces fonctions. Fournissez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord tous les répertoires de sortie requis. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas propagées aux autres exemples.

Les exemples de conversion utilisent `ConvertErrorAction::Delete`, qui permet de supprimer les éléments impossibles à conformer à la norme sélectionnée. Examinez le journal de conversion et validez le PDF enregistré avant de vous fier à sa conformité. Les exemples ne vérifient pas la valeur de retour de `Convert()`.

## Convertir PDF en PDF/X-4

Configurer la conversion PDF_X_4 et une intention de sortie FOGRA39. Si le fichier ISOcoated_v2_eci.icc se trouve à côté du PDF d’entrée, l’assigner comme profil ICC ; sinon, l’exemple laisse IccProfileFileName non défini.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) avec le chemin du rapport, `PDF_X_4` et `ConvertErrorAction::Delete`.
1. Si `ISOcoated_v2_eci.icc` existe à côté du fichier d'entrée, attribuez son chemin à `IccProfileFileName`.
1. Définissez `OutputIntent` sur un nouveau [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/) initialisé avec `FOGRA39`.
1. Passez les options à [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
