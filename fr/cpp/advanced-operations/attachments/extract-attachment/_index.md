---
title: "Extraire les pièces jointes d’un PDF en C++"
linktitle: "Extraire les pièces jointes d’un PDF"
type: docs
weight: 50
url: /fr/cpp/extract-attachment/
description: "Extrayez un fichier intégré par son nom, consultez ses métadonnées et enregistrez le fichier associé à une annotation de pièce jointe en C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Enregistrer les pièces jointes PDF et lire les métadonnées du fichier en C++"
Abstract: "Recherchez un fichier précis dans la collection de fichiers intégrés ou enregistrez tous les fichiers dans un répertoire. Un exemple séparé récupère la première pièce jointe à la page 1."
---

Utilisez la collection [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) pour récupérer les pièces jointes du document. Pour un fichier joint à une page, lisez les annotations de cette page.

Indiquez le chemin du PDF dans `inputFile`. Pour `outputFile`, choisissez un emplacement accessible en écriture. Pour `outputDir`, indiquez un répertoire existant. Si deux fichiers portent le même nom, le second peut écraser le premier.

## Extraire une pièce jointe par son nom

Cet exemple enregistre la première pièce jointe nommée `rfc822.txt` dans `outputFile`.

1. Ouvrez `inputFile` avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez les spécifications de fichiers retournées par [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. Comparez [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) avec `rfc822.txt` pour chaque entrée.
1. À la première correspondance, créez `outputFile` avec [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) et utilisez [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) pour y copier le contenu du flux renvoyé par [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/).
1. Appelez [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) sur le flux de sortie et quittez la fonction. Si aucun nom ne correspond, lancez `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## Extraire toutes les pièces jointes et afficher leurs métadonnées

L’exemple suivant enregistre chaque fichier intégré dans `outputDir` et affiche ses métadonnées dans la console.

1. Ouvrez `inputFile` avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) et traitez chaque [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dans la collection.
1. Lisez le nom avec [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). S'il est vide, essayez [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). Si les deux sont vides, générez un nom tel que `attachment_1.bin`.
1. Affichez le nom sélectionné ainsi que la description provenant de [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) et le type MIME provenant de [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. Si [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) renvoie un objet [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/), affichez la date de création, la date de modification et la taille avec [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/), et [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. Utilisez [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) pour extraire le nom du fichier sans le chemin du répertoire. Si le nom est vide ou vaut `.` ou `..`, générez un autre nom. Utilisez ensuite [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) pour construire le chemin dans `outputDir`.
1. Créez le fichier de sortie avec [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Utilisez [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) pour y copier le contenu du flux renvoyé par [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/), puis appelez [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) sur le flux de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## Extraire un fichier d’une annotation de pièce jointe

Un objet [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) associe un fichier à un emplacement sur une page PDF. Pour récupérer le fichier, parcourez les annotations de cette page.

Cet exemple ne vérifie que la page 1. Pour les pages contenant des types d'annotations mixtes, vérifiez le type d'annotation avant d'appeler `ExplicitCast`.

1. Ouvrez `inputFile` avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Accédez aux pages avec [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) et sélectionnez la page 1 avec [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Appelez [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et parcourez la collection [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. Utilisez `ExplicitCast` pour convertir l’annotation en objet [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/). Si le résultat est nul, passez à l’annotation suivante.
1. Appelez [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) pour récupérer l’objet [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). Extrayez le nom de base de [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) avec [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/).
1. Préfixez le nom avec `extracted-` et utilisez [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) pour construire le chemin dans `outputDir`.
1. Créez le fichier de sortie avec [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Utilisez [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) pour y copier le contenu du flux renvoyé par [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/), puis appelez [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) sur le flux de sortie.
1. Quittez la fonction après avoir enregistré le premier fichier. Si la boucle se termine sans enregistrer de fichier, affichez un message.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## Articles connexes sur les pièces jointes

- [Gérer les pièces jointes des PDF](/pdf/fr/cpp/attachments/)
- [Ajouter une pièce jointe à un PDF](/pdf/fr/cpp/add-attachment-to-pdf-document/)
- [Supprimer les pièces jointes d’un PDF](/pdf/fr/cpp/removing-attachment-from-an-existing-pdf/)
- [Créer et gérer des porte-documents PDF](/pdf/fr/cpp/portfolio/)
