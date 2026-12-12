---
title: Convertir et valider PDF/E en C++
linktitle: Convertir PDF en PDF/E
type: docs
weight: 110
url: /fr/cpp/convert-pdf-to-pdfe/
description: Convertir des PDF en PDF/E-1 et valider les documents conformément à la norme PDF/E-1.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF en PDF/E à l’aide de C++
Abstract: Convertir un document en PDF/E-1 avec un rapport de conversion. Valider un PDF existant par rapport à PDF/E-1 et afficher le résultat sans le modifier.
---

Convertir des PDF en PDF/E-1 et valider les documents conformément à la norme PDF/E-1.

Configurez le Aspose.PDF for C++ avant d’exécuter ces fonctions. Fournissez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord tous les répertoires de sortie requis. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transférables aux autres exemples.

Les exemples de conversion utilisent `ConvertErrorAction::Delete`, qui peut supprimer les éléments qui ne peuvent pas être conformes à la norme sélectionnée. Examinez le journal de conversion et validez le PDF sauvegardé avant de vous fier à sa conformité. Les exemples ne vérifient pas la valeur de retour de `Convert()`.

## Convertir le PDF en PDF/E-1

Utiliser PdfFormat::PDF_E_1, générer un rapport de conversion .log.xml, et enregistrer le PDF résultant.

1. Ouvrez le PDF d’entrée sous [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dériver le chemin du rapport `.log.xml` à partir de `outputFile`.
1. Convertissez en `PdfFormat::PDF_E_1` à l'aide de [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) et `ConvertErrorAction::Delete`.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Valider la conformité PDF/E-1

Appeler Validate() pour PDF_E_1 et afficher son résultat booléen. Le nom du fichier de sortie désigne le rapport de validation, et non un PDF converti. Le document d'entrée n'est ni enregistré ni modifié.

1. Ouvrez le PDF d'entrée.
1. Appelez [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) avec le chemin du rapport et [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. Imprimez si le document est conforme.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## Guides de conversion associés

- [PDF Conversion](/pdf/fr/cpp/converting/)
