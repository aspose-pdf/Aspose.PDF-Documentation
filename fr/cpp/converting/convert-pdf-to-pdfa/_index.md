---
title: Convertir PDF en PDF/A en C++
linktitle: Convertir PDF en PDF/A
type: docs
weight: 100
url: /fr/cpp/convert-pdf-to-pdfa/
description: Convertir des PDF en PDF/A-1b, PDF/A-3a ou PDF/A-4 avec journalisation, substitution de police, pièces jointes et balisage automatique.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF vers PDF/A à l’aide de C++
Abstract: Créer une sortie PDF/A avec des rapports de conversion et une substitution de police, une intégration de pièces jointes ou un balisage automatique (facultatifs). Un exemple séparé valider PDF/A-1b sans enregistrer de PDF converti.
---

Convertir des PDF en PDF/A-1b, PDF/A-3a ou PDF/A-4 avec journalisation, substitution des polices, pièces jointes et balisage automatique.

Configurez le Aspose.PDF for C++ avant d’exécuter ces fonctions. Transmettez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord les répertoires de sortie nécessaires. Chaque fonction constitue un exemple indépendant, et ses options ne sont pas transférées aux autres exemples.

Les exemples de conversion utilisent `ConvertErrorAction::Delete`, qui permet de supprimer des éléments ne pouvant pas respecter la norme sélectionnée. Examinez le journal de conversion et validez le PDF sauvegardé avant de vous fonder sur sa conformité. Les exemples ne vérifient pas la valeur de retour de `Convert()`.

## Convertir PDF en PDF/A-1b

Convertir en PDF_A_1B et générer un rapport de conversion .log.xml à côté du fichier PDF généré.

1. Ouvrez le PDF d’entrée comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Déduisez le chemin du rapport `.log.xml` à partir de `outputFile`.
1. Sélectionnez `PdfFormat::PDF_A_1B` pour [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) et utilisez `ConvertErrorAction::Delete`.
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

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Remplacer une police manquante

Tentez de localiser AgencyFB. S’il est absent, enregistrez une substitution de police simple de AgencyFB vers Arial avant la conversion vers PDF/A-1b. Assurez-vous qu’Arial est installé.

1. Rechercher AgencyFB avec [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).. Si elle est manquante, ajouter une [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) à partir d’AgencyFB vers Arial.
1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dériver le chemin du rapport de conversion et sélectionner `PdfFormat::PDF_A_1B`.
1. Appelez [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) avec le format sélectionné et `ConvertErrorAction::Delete`.
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Convertir PDF avec une pièce jointe

Ouvrir attachmentFile, l’intégrer avec son nom de fichier d’origine et la description « Image attachment », puis le convertir en PDF_A_3A. Conserver le flux de pièce jointe disponible jusqu’à la sauvegarde.

1. Ouvrez l’entrée PDF comme [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dériver le chemin du rapport de conversion et ouvrir `attachmentFile` comme un flux lisible.
1. Créez un [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) avec le nom d’origine de la pièce jointe et l’ajouter à la [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/). du document.
1. Convertissez en `PdfFormat::PDF_A_3A` avec [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Activer le balisage automatique

Configurez PdfFormatConversionOptions pour PDF_A_1B, activez AutoTaggingSettings et choisissez HeadingRecognitionStrategy::Auto avant la conversion.

1. Ouvrez l’PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) avec le chemin du rapport, `PDF_A_1B` et `ConvertErrorAction::Delete`.
1. Créez [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), définir `EnableAutoTagging` sur `true`, et sélectionner `HeadingRecognitionStrategy::Auto`.
1. Assigner les paramètres de balisage aux options de conversion et transmettre les options à [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Convertir PDF en PDF/A-4

Convertir d’abord en PDF version 2.0, puis en PDF_A_4. L’exemple génère des rapports séparés .pdf20.log.xml et .log.xml.

1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dériver des chemins de rapports `.pdf20.log.xml` et `.log.xml` distincts à partir de `outputFile`.
1. Appelez [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) pour `PdfFormat::v_2_0`, puis pour `PdfFormat::PDF_A_4`, en utilisant `ConvertErrorAction::Delete` pour les deux appels.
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

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Valider la conformité PDF/A-1b

Appelez Validate() pour PDF_A_1B et affichez son résultat booléen. Ici, outputFile est le chemin du rapport de validation, et non un fichier PDF ; l’exemple ne modifie pas et n’enregistre pas le fichier PDF d’entrée.

1. Ouvrez le PDF d'entrée.
1. Appelez [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) avec le chemin du rapport et [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B.
1. Affichez si la validation a réussi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## Guides de conversion associés

- [Conversion PDF](/pdf/fr/cpp/converting/)
- [ Supprimer PDF/A Informations de conformité ](/pdf/fr/cpp/convert-pdfa-to-pdf/)
