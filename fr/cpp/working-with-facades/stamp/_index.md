---
title: Configurer les tampons d’image et de texte PDF en C++
linktitle: Classe Tampon
type: docs
weight: 150
url: /fr/cpp/stamp-class/
description: Créer des tampons d’image, de page PDF et de texte avec placement, rotation, transparence et sélection de page à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Configurer et appliquer les objets tampon PDF en C++
Abstract: Utiliser la facade Tampon avec PdfFileStamp pour appliquer des images, des pages PDF et du texte mis en forme. Les exemples configurent l’origine, la taille, la rotation, le placement en arrière-plan, l’opacité et les pages cibles.
---

Utilisez [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) pour créer des timbres d’image, de page PDF et de texte, avec positionnement, rotation, opacité et sélection de page.

Ces exemples utilisent Aspose::Pdf::Facades::Stamp. Fournissez le fichier image ou tampon PDF requis ; l’exemple sur PDF pages utilise la page 1 de la source du tampon.

Les extraits sont des fonctions d’exemple indépendantes accompagnées des inclusions de leur SDK et des espaces de noms d’exemple. Configurez Aspose.PDF for C++, fournissez les ressources d’entrée référencées par l’exemple et choisissez des chemins de sortie inscriptibles. Les exemples conservent les noms de champs source, les index de page, les coordonnées et les options.

## Flux de travail de tampon

- [Ajouter une estampe d’image de fond](#add-background-image-stamp)
- [Ajouter une timbre d’image](#add-image-stamp)
- [Ajouter la page PDF comme timbre](#add-pdf-page-as-stamp)
- [Ajouter le tampon rotatif à PDF](#add-rotating-stamp-to-pdf)
- [Ajouter un tampon aux pages spécifiques](#add-stamp-to-specific-pages)
- [Ajouter un tampon de texte avec l’état du texte](#add-text-stamp-with-text-state)

## Ajouter un filigrane d’image de fond {#add-background-image-stamp}

Appliquer une timbre d’image derrière le contenu de la page avec une opacité de 0,35, une rotation de 45 degrés, une taille de 160 par 80, et une origine (200, 300).

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) et [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Liez l’image du tampon à [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. L’ensemble est l’arrière-plan via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Définissez l’opacité via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) à l’aide des valeurs d’exemple.
1. Définissez la qualité via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) à l’aide des valeurs d’exemple.
1. Définissez la rotation via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Définissez les dimensions de l timbre d’image avec [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Définissez la position du tampon avec [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Appliquez la timbre configurée avec [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
}
```

## Ajouter une timbre d'image {#add-image-stamp}

Appliquer un tampon d’image d’ID 1 aux coordonnées (36, 520).

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) et [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Liez l'entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Liez l’image de tampon à [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Définissez l’identifiant d’estampille via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Définissez la position de la vignette avec [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Appliquez la timbre configurée avec [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
}
```

## Ajouter la page PDF comme timbre {#add-pdf-page-as-stamp}

Utilisez la page 1 de stampPdf comme cachet sur la page 1 de la cible PDF aux coordonnées (36, 250).

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) et [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).}.
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Liez la page PDF source avec [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/).
1. Définissez le numéro de page via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Définissez la position de la timbre avec [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Appliquez la timbre configurée avec [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
}
```

## Ajouter le tampon tournant à PDF {#add-rotating-stamp-to-pdf}

Placer une timbre d'image de 100 par 100 sur la page 1, à mi-largeur et mi-hauteur de la page, et le faire pivoter de 90 degrés.

1. Créez [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/), [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) et [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Liez l’image de tampon avec [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Le jeu est configuré en arrière-plan via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) à l’aide des valeurs d’exemple.
1. Définissez les pages via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Définissez la rotation via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d'exemple.
1. Définissez l'emplacement du tampon avec [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Lisez la largeur de la page avec [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Lisez la hauteur de la page avec [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Définissez les dimensions de la timbre d’image à l’aide de [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Appliquez la tampon configurée avec [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
}
```

## Ajouter le tampon aux pages spécifiques {#add-stamp-to-specific-pages}

Limiter le tampon d’image à la page 1 avec une taille de 120 par 60 et une origine (400, 40).

1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) et [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Liez l’image du tampon avec [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Définissez les pages via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Définissez la position de tampon avec [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Définissez les dimensions de l’estampille d’image à l’aide de [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Appliquez le tampon configuré avec [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
}
```

## Ajouter un tampon de texte avec l’état du texte {#add-text-stamp-with-text-state}

Lier du texte d’approbation formaté et un TextState à un tampon, puis l’appliquer en (36, 700) avec une rotation de 15 degrés.

1. Créez le contenu textuel et la mise en forme avec [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Configurez l’apparence du texte via [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/).
1. Créez [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) et [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Liez le texte de tampon formaté à [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/).
1. Définissez le style du texte de tampon avec [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/).
1. Définissez la position de la timbre avec [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Définissez la rotation via [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) en utilisant les valeurs d’exemple.
1. Appliquez la timbre configurée avec [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Enregistrez le PDF résultant avec [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
}
```
