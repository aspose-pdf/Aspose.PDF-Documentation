---
title: Traitement de PDF avec LowCode en C++
linktitle: Traitement de PDF avec LowCode
type: docs
weight: 220
url: /fr/cpp/lowcode-pdf-processing/
description: Convertir, fusionner, linéariser, chiffrer et signer des PDF, extraire du texte, aplattir les champs de formulaire et ajouter des tableaux à l’aide de l’API LowCode C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Utiliser l’API LowCode C++ pour la Conversion et le Traitement de PDF
Abstract: Découvrez comment configurer les entrées et sorties de fichiers et exécuter des opérations sur PDF à l’aide des processeurs LowCode d’Aspose.PDF for C++++. Les exemples couvrent la conversion DOCX, l’extraction de texte, l’aplatissement de formulaire, la linéarisation, le chiffrement, la signature, la génération de tableaux et la fusion.
---

L'espace de noms [Aspose::Pdf::LowCode](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/) fournit des processeurs pour les tâches PDF courantes. Créez un processeur et ses options, inscrivez les chemins d’entrée et de sortie avec [FileDataSource](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/filedatasource/),, puis appelez `Process()`. L’extraction de texte renvoie son contenu via un [ResultContainer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/resultcontainer/).

Ajoutez le code source pertinent à un projet configuré avec Aspose.PDF for C++", appliquez votre licence et appelez la fonction d’exemple avec vos chemins de fichiers. Utilisez des chemins d’entrée et de sortie différents, et créez le répertoire de sortie avant d’exécuter un exemple qui écrit un fichier.

## Convertir PDF en DOCX

Convertir un PDF en document Word au format de sortie DOCX.

1. Créez un [DocConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/docconverter/) et [PdfToDocOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/pdftodocoptions/).
2. Définissez le format d’enregistrement sur `SaveFormat::DocX`.
3. Ajoutez le chemin d’entrée PDF et le chemin de sortie `.docx`, puis appelez `Process()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Extraire le texte d’un PDF

Lire le texte à partir d’un PDF et afficher chaque résultat dans la console.

1. Créez un [TextExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractor/) et [TextExtractorOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractoroptions/).
2. Ajoutez le chemin d’entrée PDF et appelez `Process()`.
3. Parcourez la collection de résultats et afficher chaque résultat à l’aide de `ToString()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

## Aplatisser tous les champs de formulaire PDF

Aplatir chaque champ d’un formulaire PDF rempli, de sorte que son apparence visible devienne une partie intégrante du contenu de la page.

1. Créez un [FormFlattener](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattener/) et un [FormFlattenAllFieldsOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattenallfieldsoptions/).
2. Ajoutez le formulaire PDF rempli et le chemin de sortie PDF.
3. Appelez `Process()` pour enregistrer le formulaire aplatissé.

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Linéariser un PDF

Préparer un PDF pour le chargement progressif en enregistrant une copie linéarisée.

1. Créez un [Optimizer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizer/) et un [OptimizeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizeoptions/).
2. Ajoutez les chemins d’entrée et de sortie PDF.
3. Appelez `Process()` pour écrire le PDF linéarisé.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Chiffrez un PDF avec AES-256

Protégez un PDF à l’aide de mots de passe propriétaire et utilisateur, et restreignez les autorisations des utilisateurs à l’aide du préréglage ForbidAll.

1. Créez un processeur [Security](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/security/).
2. Créez [EncryptionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/encryptionoptions/) avec les mots de passe du propriétaire et de l’utilisateur, le préréglage de privilège ForbidAll et l’algorithme AES-256.
3. Ajoutez les chemins d’entrée et de sortie PDF, puis appelez `Process()`.
4. Lisez le premier résultat d’opération et affichez le chemin de sortie renvoyé par `ToFile()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

## Ajouter une signature numérique visible à un PDF

Signez la première page d’un PDF et placez une signature visible dans un rectangle spécifié. Utilisez un PDF comportant au moins une page et un certificat PFX ou P12 contenant la clé privée.

1. Créez un processeur [Signature](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signature/) et initialiser [SignOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signoptions/) avec le chemin du certificat et le mot de passe.
2. Définissez le numéro de page à 1, activer la visibilité de la signature et spécifier le rectangle ainsi que la raison de la signature.
3. Ajoutez les chemins d’entrée et de sortie PDF, puis appelez `Process()` pour enregistrer le PDF signé.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Ajouter un tableau à un PDF

Ajoutez un tableau à deux colonnes avec une ligne d’en-tête et une ligne de données à un PDF existant.

1. Créez un [TableGenerator](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablegenerator/) et un [TableOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tableoptions/).. Ajouter les chemins d’entrée et de sortie pour PDF.
2. Appelez la méthode AddTable sur les options, puis utilisez [TableBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablebuilder/) et [TableRowBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablerowbuilder/) pour créer deux lignes comportant deux cellules chacune.
3. Utilisez [TableCellBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablecellbuilder/) pour ajouter un fragment de texte à chaque cellule, puis appelez la méthode Process pour enregistrer le PDF.

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

## Fusionner deux documents PDF

Combiner deux fichiers PDF en un seul fichier. Les pages du premier fichier d’entrée apparaissent avant les pages du deuxième fichier.

1. Créez un [Merger](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/merger/) et un [MergeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/mergeoptions/).
2. Ajoutez les deux chemins d’entrée PDF dans l’ordre dans lequel leurs pages doivent apparaître.
3. Ajoutez le chemin de sortie PDF et appelez `Process()` pour écrire le fichier fusionné.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

Voir [Aspose.PDF for C++ API Reference](https://reference.aspose.com/pdf/cpp/) pour l'API complète.
