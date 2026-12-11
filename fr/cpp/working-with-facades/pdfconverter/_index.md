---
title: Rendre des PDFs et fusionner des images en C++
linktitle: Classe PdfConverter
type: docs
weight: 70
url: /fr/cpp/pdfconverter-class/
description: Rendre les pages PDF en images JPEG et combiner les images d'entrée en sortie JPEG, TIFF ou PDF à l'aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Rendre des pages PDF et fusionner des images en C++
Abstract: Utiliser PdfConverter pour rendre les pages PDF, configurer la résolution et la sélection de pages, et substituer les polices pendant la conversion. Les exemples d'images permettent de créer des compositions horizontales, verticales et centrées, un TIFF multifenêtre et un PDF contenant des images fusionnées.
---

Utilisez [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) pour générer des pages PDF sous forme d’images JPEG et combiner les images d’entrée en sortie JPEG, TIFF ou PDF.

Les fonctions de conversion écrivent des fichiers JPEG numérotés dans le dossier de sortie. Les fonctions de fusion d’images trient les fichiers correspondant à MergeImages*.jpg dans le répertoire d’entrée et échouent si aucun n’existe. La variante TIFF utilise Document et TiffDevice plutôt que MergeImagesAsTiff, conformément à la solution de contournement de compatibilité fournie.

Les extraits sont des fonctions exemples indépendantes accompagnées de leurs inclusions SDK et de leurs espaces de noms exemples. Configurez Aspose.PDF for C++, fournissez les ressources d’entrée référencées par l’exemple, et choisissez des chemins de sortie inscriptibles. Les exemples conservent les noms des champs sources, les index de page, les coordonnées et les options.

## Flux de travail PdfConverter

- [Afficher les pages PDF sous forme d’images JPEG](#render-pdf-pages-as-jpeg-images)
- [Rendre les pages avec les paramètres de résolution et de CropBox](#render-pages-with-resolution-and-cropbox-settings)
- [Convertir avec substitution de police](#convert-with-font-substitution)
- [Fusionner les images verticalement](#merge-images-vertically)
- [ Fusionner les images horizontalement ](#merge-images-horizontally)
- [ Fusionner des images en mode Center ](#merge-images-with-center-mode)
- [Créer un TIFF multipage à partir d'images](#create-a-multipage-tiff-from-images)
- [Placer les images fusionnées dans un PDF](#place-merged-images-in-a-pdf)

## Rendre les pages PDF sous forme d’images JPEG {#render-pdf-pages-as-jpeg-images}

Rendre le PDF et écrire chaque image de page dans un fichier JPEG numéroté.

1. Créez [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer le rendu de la page avec [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. Rechercher une autre image avec [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. Écrivez chaque image avec [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfConverter;

	void ConvertPdfPagesToImages01(String inputFile, String outputFolder)
	{
		auto converter = MakeObject<PdfConverter>();
		converter->BindPdf(inputFile);

		converter->DoConvert();
		System::IO::Directory::CreateDirectory_(outputFolder);
		int imageNumber = 1;
		while (converter->HasNextImage())
		{
			String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
			converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
			++imageNumber;
		}
	}
}
```

## Rendre des pages avec des paramètres de résolution et de CropBox {#render-pages-with-resolution-and-cropbox-settings}

Rendu à partir de la page 2 à 600 DPI en utilisant les coordonnées de la boîte de recadrage (CropBox) et la présentation sous forme de production.

1. Créez [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez le type de coordonnée via [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) à l’aide des valeurs d’exemple.
1. Définissez la résolution via [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) en utilisant les valeurs d’exemple.
1. Définissez le mode de présentation du formulaire via [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) à l’aide des valeurs d’exemple.
1. Définissez la page de démarrage via [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) à l’aide des valeurs d’exemple.
1. Préparer le rendu de la page avec [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. Vérifiez une autre image avec [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. Écrivez chaque image avec [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Devices/FormPresentationMode.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/PageCoordinateType.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void ConvertPdfPagesToImages02(String inputFile, String outputFolder)
{
    auto converter = MakeObject<PdfConverter>();
    converter->BindPdf(inputFile);
    converter->set_CoordinateType(PageCoordinateType::CropBox);
    converter->set_Resolution(MakeObject<Devices::Resolution>(600));
    converter->set_FormPresentationMode(Devices::FormPresentationMode::Production);
    converter->set_StartPage(2);
    converter->DoConvert();
    System::IO::Directory::CreateDirectory_(outputFolder);
    int imageNumber = 1;
    while (converter->HasNextImage())
    {
        String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
        converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
        ++imageNumber;
    }
}
}
```

## Convertir avec substitution de police {#convert-with-font-substitution}

Substituer temporairement Helvetica par Arial pendant le rendu. Supprimer la substitution après la conversion et dans le chemin des exceptions.

1. Créez [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Préparer le rendu de la page avec [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. Vérifiez une autre image avec [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. Écrivez chaque image avec [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void ConvertWithFontSubstitution(String inputFile, String outputFolder)
{
    auto substitutions = Aspose::Pdf::Text::FontRepository::get_Substitutions();
    auto substitution = MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"Helvetica", u"Arial");
    substitutions->Add(substitution);
    try
    {
        auto converter = MakeObject<PdfConverter>();
        converter->BindPdf(inputFile);

        converter->DoConvert();
        System::IO::Directory::CreateDirectory_(outputFolder);
        int imageNumber = 1;
        while (converter->HasNextImage())
        {
            String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
            converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
            ++imageNumber;
        }
    }
    catch (...)
    {
        substitutions->Remove(substitution);
        throw;
    }
    substitutions->Remove(substitution);
}
}
```

## Fusionner les images verticalement {#merge-images-vertically}

Trier les entrées JPEG correspondantes et les combiner verticalement en une sortie JPEG.

1. Combiner les flux d’images préparés avec [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages01(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Vertical, 1, 1);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
}
```

## Fusionner les images horizontalement {#merge-images-horizontally}

Trier les entrées JPEG correspondantes et les combiner horizontalement en une sortie JPEG.

1. Combinez les flux d’images préparés avec [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages02(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Horizontal, 1, 1);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
}
```

## Fusionner les images en mode Centre {#merge-images-with-center-mode}

Combiner les entrées JPEG correspondantes à l’aide du mode Center et des arguments d’espacement 2 par 2 fournis.

1. Combiner les flux d’images préparés avec [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages03(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Center, 2, 2);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
}
```

## Créer un TIFF multipage à partir d'images {#create-a-multipage-tiff-from-images}

Créez une page PDF par image d’entrée et générez le document temporaire sous la forme d’un TIFF multipage à 24 bits à 72 DPI.

1. Collectez et trier les images d’entrée correspondantes.
1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajouter une page contenant chaque image d'entrée.
1. Configurez [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/) pour une sortie en 24 bits et une résolution de 72 DPI.
1. Écrivez le TIFF multipage avec [TiffDevice::Process()](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/process/) et fermer le flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <algorithm>
#include <drawing/bitmap.h>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages04(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    // C++ 26.9 cannot use MergeImagesAsTiff because its drawing runtime
    // lacks frame enumeration. Render one image per TIFF frame instead.
    auto document = MakeObject<Document>();
    for (auto stream : streams)
    {
        auto bitmap = MakeObject<System::Drawing::Bitmap>(stream);
        int width = bitmap->get_Width();
        int height = bitmap->get_Height();
        stream->set_Position(0);
        auto page = document->get_Pages()->Add();
        page->SetPageSize(width, height);
        page->AddImage(stream, MakeObject<Rectangle>(0, 0, width, height));
    }
    auto settings = MakeObject<Devices::TiffSettings>();
    settings->set_Depth(Devices::ColorDepth::Format24bpp);
    auto device = MakeObject<Devices::TiffDevice>(MakeObject<Devices::Resolution>(72), settings);
    auto output = System::IO::File::Create(outputFile);
    device->Process(document, 1, document->get_Pages()->get_Count(), output);
    output->Close();
}
}
```

## Placer les images fusionnées dans un PDF {#place-merged-images-in-a-pdf}

Fusionner les images d’entrée verticalement, placer l’image fusionnée sur une nouvelle page PDF, puis enregistrer le PDF.

1. Créez ou ouvrez le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et préparez ses pages comme indiqué.
1. Combinez les flux d’images préparés avec [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages05(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Vertical, 1, 1);
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(mergedImage, MakeObject<Rectangle>(10, 120, 400, 720));
    document->Save(outputFile);
}
}
```
