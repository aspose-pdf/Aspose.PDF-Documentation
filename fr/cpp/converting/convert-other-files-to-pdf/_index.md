---
title: Convertir d'autres formats de fichiers en PDF en C++
linktitle: Convertir d'autres formats de fichiers en PDF
type: docs
weight: 80
url: /fr/cpp/convert-other-files-to-pdf/
description: Convertir du texte, du LaTeX, du Markdown, du PostScript, du XPS et du XML avec des feuilles de style XSL-FO en PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Générer des PDF à partir de texte, LaTeX, Markdown et XPS en C++
Abstract: Découvrez comment créer des PDF à partir de texte brut ou préformaté, de LaTeX, de Markdown, de PostScript, de XPS et de XML avec Aspose.PDF for C++. Les exemples couvrent les sauts de page, les dossiers personnalisés pour les polices PostScript et la conversion XML avec une feuille de style XSL-FO.
---

Créez des documents PDF à partir de texte, de balisage et de formats de description de page à l’aide d’Aspose.PDF for C++++. Utilisez les options de chargement spécifiques aux formats LaTeX, Markdown, PostScript, XPS et XML avec une feuille de style XSL-FO, ou générez des paragraphes PDF à partir de fichiers texte.

## Convertir du texte brut en PDF

Lire un fichier texte entier et placer son contenu dans un fragment de texte PDF.

1. Lisez le fichier d’entrée avec System::IO::File::ReadAllText().
1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contenant le texte.
1. Ajoutez le fragment à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Sauvegarder le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## Convertir le texte préformaté avec sauts de page

Traiter un fichier texte ligne par ligne en utilisant une police à chasse fixe et des marqueurs explicites de saut de page.

Assurez-vous que Courier New est disponible. Une ligne commençant par un saut de page est traitée comme un marqueur de saut de page ; tout autre texte sur cette ligne n’est pas ajouté. À un tel marqueur, le traitement s’arrête si le nombre de pages est déjà supérieur à 3.

1. Lisez le fichier d’entrée à l’aide de System::IO::File::ReadAllLines().
1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide et ajouter une page avec [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Définissez les marges gauche et droite et configurer une police Courier New de 12 points via [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/).
1. Parcourez les lignes et vérifier la présence d’un caractère de saut de page en début de ligne.
1. Ajoutez une page et réappliquer le formatage lorsqu’un marqueur de saut de page est trouvé, sous réserve de la protection du nombre de pages de la source.
1. Pour les autres lignes, ajoutez un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) à la page.
1. Enregistrez le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## Convertir LaTeX en PDF

Charger la source LaTeX avec des options spécifiques au format et l’enregistrer en tant que PDF.

1. Créez [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/).
1. Construire un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) avec le chemin du fichier d’entrée et les options de chargement.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Convertir le Markdown en PDF

Charger la source Markdown avec les options spécifiques au format et l’enregistrer en tant que PDF.

1. Créez [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/).
1. Construisez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à partir du chemin du fichier d’entrée et des options de chargement.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## Convertir PostScript en PDF

Charger la source PostScript avec les options spécifiques au format et l’enregistrer en PDF.

1. Créez [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Construire un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à partir du chemin du fichier d'entrée et des options de chargement.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir du PostScript avec des dossiers de police personnalisés

Fournir des dossiers de recherche de polices lors du chargement d’un fichier PostScript.

Remplacez les chemins d’accès d’exemple au dossier Windows par des répertoires disponibles sur votre système. Le nom du fichier source et la fonction conservent l’orthographe erronée « avdanced » issue de l’exemple fourni.

1. Créez [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Créez un tableau contenant les chemins des dossiers de police.
1. Assignez le tableau à FontsFolders.
1. Construisez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à partir du chemin d’entrée et des options.
1. Sauvegarder le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir XPS en PDF

Chargez la source XPS avec les options spécifiques au format et enregistrez-la en tant que PDF.

1. Créez [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/).
1. Construisez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à partir du chemin du fichier d’entrée et des options de chargement.
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Convertir XML à l’aide d’une feuille de style XSL-FO {#convert-xml-with-an-xsl-fo-stylesheet}

Charger XML à l’aide d’une feuille de style XSLT associée via XslFoLoadOptions.

Fournir à la fois le XML et son fichier XSLT correspondant. La substitution de chemin d’accès attend un fichier .xml en minuscules ; les erreurs d’analyse sont configurées pour déclencher immédiatement une exception.

1. Dériver le chemin de la feuille de style en remplaçant .xml dans le chemin d’entrée par .xslt.
1. Créez [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) avec le chemin du feuille de style.
1. Définissez ParsingErrorsHandlingType sur ThrowExceptionImmediately.
1. Construire une [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) à partir du chemin et des options XML.
1. Enregistrez le fichier de sortie sous [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
