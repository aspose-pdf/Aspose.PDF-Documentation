---
title: Créer des documents PDF en C++
linktitle: Créer des documents PDF
type: docs
weight: 10
url: /fr/cpp/create-pdf-document/
description: Créer des documents PDF à partir de texte et rendre les PDF numérisés consultables grâce à Tesseract OCR à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des PDF texte et des documents numérisés consultables en C++
Abstract: Découvrez comment créer une page PDF contenant du texte avec Aspose.PDF for C++. Utilisez un rappel externe hOCR de Tesseract pour ajouter du texte consultable à un PDF numérisé, ou générez des pages en images et combinez la sortie PDF de Tesseract.
---

Créer des documents PDF à partir de texte et rendre les PDF numérisés consultables grâce à Tesseract OCR à l’aide d’Aspose.PDF for C++++.

Les exemples ci-dessous couvrent trois flux de travail : la création d’un nouveau document, l’ajout de texte OCR via un rappel hOCR et la recréation d’un document à partir des pages rendues. Chaque fonction accepte un chemin de PDF de sortie via `outputFile`. Les exemples d’OCR acceptent également un PDF existant via `inputFile`.

## Créer un PDF contenant du texte

L’exemple suivant crée un PDF à une seule page contenant **Hello World!**. Le paramètre `outputFile` spécifie le chemin de PDF de destination. Un `Document` nouveau ne contient aucune page, d’où la nécessité d’ajouter une page avant d’ajouter du texte.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajoutez une page via [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Ajoutez un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contenant Hello World! aux paragraphes de la page.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## Créer un PDF consultable via un rappel hOCR

Installer Tesseract et les données linguistiques requises séparément. Le rappel appelle un exécutable externe d’OCR ; Aspose.PDF consomme sa sortie hOCR pour ajouter du texte consultable au PDF numérisé. hOCR contient le texte reconnu ainsi que sa position dans l’image.

Définir `tesseractExecutable` sur l’exécutable installé et `language` sur un code linguistique installé, tel que `eng`. Définir `tessdata` sur le répertoire contenant vos données linguistiques. L’exemple passe ce chemin à Tesseract via `TESSDATA_PREFIX`.

La fonction `CreateSearchablePdf` ouvre le PDF numérisé et passe un rappel `Document::CallBackGetHocr` à `Convert(callback, true)`. Le rappel écrit chaque image fournie dans un bitmap temporaire et attend la fin du traitement par Tesseract. Son objet de nettoyage supprime le bitmap et le fichier hOCR une fois que le rappel revient ou qu’une exception se produit.

1. Fournir le chemin de l’exécutable Tesseract et un code linguistique d’OCR installé.
1. Créez une fonction de rappel `Document::CallBackGetHocr` qui enregistre chaque image sous forme d’un bitmap temporaire.
1. Exécutez Tesseract pour générer du hOCR et vérifier son code de sortie.
1. Lisez la sortie hOCR et nettoyer les fichiers temporaires.
1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) avec la fonction de rappel et vérifier le résultat renvoyé.
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## Créer un PDF interrogeable à partir des pages rendues

L'exemple `CreateSearchablePdf2` utilise la sortie PDF de Tesseract au lieu d'un rappel hOCR. Il rend chaque page source comme une image PNG à 600 DPI, exécute Tesseract pour générer un PDF interrogeable pour cette image, puis fusionne les fichiers PDF générés dans l'ordre des pages. La sortie est reconstruite à partir des images rendues, les éléments interactifs existants et la structure du document ne sont donc pas conservés par ce flux de travail.

Installez Tesseract et les données linguistiques requises avant d'exécuter l'exemple. Mettez à jour `tesseractExecutable`, `language` et `tessdata` en fonction de votre installation. Le répertoire de sortie doit déjà exister et être accessible en écriture. Cet exemple réutilise `page.png` et `page.pdf` dans ce répertoire ; utilisez un répertoire dédié ne contenant pas de fichiers portant ces noms et évitez les exécutions superposées. Les fichiers temporaires sont supprimés après chaque fusion réussie, mais peuvent demeurer si le traitement échoue.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un `PngDevice` avec une résolution de 600 DPI.
1. Définissez les chemins des fichiers temporaires dans le répertoire de sortie.
1. Créez un document vide pour le résultat combiné.
1. Rendez chaque page dans le fichier PNG temporaire et fermer le flux de sortie.
1. Exécutez Tesseract avec l’option de sortie `pdf` et vérifier son code de sortie.
1. Fusionnez le PDF généré par page dans le document résultat.
1. Supprimez l’image temporaire et le PDF par page.
1. Enregistrez le PDF combiné et recherchable dans `outputFile`.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
