---
title: Extraire le texte, les images et les pièces jointes PDF en C++
linktitle: Classe PdfExtractor
type: docs
weight: 80
url: /fr/cpp/pdfextractor-class/
description: Inspecter la disponibilité du contenu et extraire le texte des pages, les images et les pièces jointes de fichiers en utilisant les API façade avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraire le contenu et les pièces jointes PDF en C++
Abstract: Utilisez PdfExtractor pour récupérer le texte, les ressources d'images et les pièces jointes incorporées. Les exemples montrent la sélection de pages, les modes d'extraction, la sortie de flux et les vérifications de présence de contenu.
---

Utilisez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) pour inspecter la disponibilité du contenu et extraire le texte des pages, les images et les pièces jointes à l’aide des API façades.

Créez un répertoire de sortie modifiable avant d’exécuter les exemples qui y écrivent. Les échantillons spécifiques à la page nécessitent les pages 2 ou les pages 2 à 3. L’extraction récupère le contenu existant ; l’extraction textuelle ne réalise pas d’OCR.

Les extraits sont des fonctions d’exemple indépendantes伴随着 leurs imports SDK et leurs espaces de noms d’exemple. Configurez Aspose.PDF for C++, fournissez les ressources d’entrée référencées par l’exemple, et choisissez des chemins de sortie inscriptibles. Les exemples conservent les noms de champs sources, les index de page, les coordonnées et les options.

## Workflows de PdfExtractor

- [Vérifiez si PDF contient du texte ou des images](#check-if-pdf-contains-text-or-images)
- [Extraire les pièces jointes](#extract-attachments)
- [Extraire les images—mode d’extraction d’images](#extract-images-image-extraction-mode)
- [Extraire des images d'une page particulière](#extract-images-particular-page)
- [Extraire les pages de la gamme d'images](#extract-images-range-pages)
- [Extraire les images entières PDF flux](#extract-images-whole-pdf-streams)
- [Extraire les images entières PDF](#extract-images-whole-pdf)
- [Mode d’extraction de texte](#extract-text-extraction-mode)
- [Extraire le texte](#extract-text)

## Vérifier si PDF contient du texte ou des images {#check-if-pdf-contains-text-or-images}

Démarrer l'extraction de texte et d'images et afficher si le PDF contient l'un ou l'autre type de contenu.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer l'extraction de texte avec [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Vérifiez une autre page de texte avec [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Préparer l'extraction d'images avec [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Vérifiez une autre image avec [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Affichez les résultats ou les messages diagnostiques affichés dans l'exemple.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CheckIfPdfContainsTextOrImages(String inputFile)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractText();
		auto containsText = pdfExtractor->HasNextPageText();

		pdfExtractor->ExtractImage();

		auto containsImage = pdfExtractor->HasNextImage();

		String content = containsText ? (containsImage ? u"both text and image" : u"text only")
			: (containsImage ? u"image only" : u"neither text nor image");
		std::cout << "PDF contains " << content << std::endl;
	}
}
```

## Extraire les pièces jointes {#extract-attachments}

Extraire les pièces jointes et les écrire dans outputDir lorsque les noms de pièces jointes sont présents.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer l'extraction de pièce jointe avec [PdfExtractor::ExtractAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractattachment/).}
1. Lisez les noms des pièces jointes avec [PdfExtractor::GetAttachNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachnames/).
1. Écrivez les pièces jointes avec [PdfExtractor::GetAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachment/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ExtractAttachments(String inputFile, String outputDir)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractAttachment();

		if (pdfExtractor->GetAttachNames()->get_Count() > 0)
		{
			pdfExtractor->GetAttachment(outputDir);
		}
	}
}
```

## Mode d'extraction d'images {#extract-images-image-extraction-mode}

Sélectionner le mode DefinedInResources et écrire les images extraites sous forme de fichiers PNG numérotés.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez le mode d’extraction d’image via [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) à l’aide des valeurs d’exemple.
1. Préparer l'extraction d'images avec [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Vérifiez la présence d’une autre image avec [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Écrivez chaque image avec [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/ExtractImageMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesImageExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractImageMode(ExtractImageMode::DefinedInResources);
    pdfExtractor->ExtractImage();

    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.png");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Png());
    }
}
}
```

## Extraire les images d’une page particulière {#extract-images-particular-page}

Extraire les images de la page 2 et écrire des fichiers JPEG numérotés.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez la page de démarrage via [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) en utilisant les valeurs d’exemple.
1. Définissez la page finale via [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) à l’aide des valeurs d’exemple.
1. Préparer l'extraction d'images avec [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Rechercher une autre image avec [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Écrivez chaque image avec [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesParticularPage(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(2);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
}
```

## Extraire les pages de plage d'images {#extract-images-range-pages}

Extraire les images des pages 2 à 3 et écrire des fichiers JPEG numérotés.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez la page de démarrage via [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) en utilisant les valeurs d’exemple.
1. Définissez la page finale via [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) en utilisant les valeurs d’exemple.
1. Préparer l'extraction d'images avec [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Rechercher une autre image avec [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Écrivez chaque image avec [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesRangePages(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(3);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
}
```

## Extraire les flux entiers d’images PDF {#extract-images-whole-pdf-streams}

Extraire les images à partir du PDF et écrire chaque JPEG via un flux de fichiers.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer l’extraction d’image avec [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Vérifiez une autre image avec [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Écrivez chaque image avec [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDFStreams(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
}
```

## Extraire les images entières PDF {#extract-images-whole-pdf}

Extraire les images du PDF directement vers des chemins JPEG numérotés.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer l'extraction d'images avec [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Rechercher une autre image avec [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Écrivez chaque image avec [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDF(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        ++index;
        pdfExtractor->GetNextImage((outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg"));
    }
}
}
```

## Mode d'extraction de texte {#extract-text-extraction-mode}

Définir le mode d’extraction sur la valeur numérique 1 et écrire le texte de chaque page extraite dans un fichier distinct.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez le mode d'extraction de texte via [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) à l'aide des valeurs d'exemple.
1. Préparer l'extraction de texte avec [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Vérifiez une autre page de texte avec [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Écrivez chaque page de texte avec [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractTextExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractTextMode(1);
    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText(
            (outputDir + u"/" + String(u"sample") + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
}
```

## Extraire le texte {#extract-text}

Écrire le texte de la page extraite dans des fichiers texte numérotés.

1. Créez [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer l'extraction de texte avec [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Vérifiez une autre page de texte avec [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Écrivez chaque page de texte avec [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractText(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText((outputDir + u"/" + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
}
```
