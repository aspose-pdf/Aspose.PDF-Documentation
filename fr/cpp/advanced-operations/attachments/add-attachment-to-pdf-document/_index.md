---
title: "Ajouter une pièce jointe à un PDF en C++"
linktitle: "Ajouter une pièce jointe à un PDF"
type: docs
weight: 10
url: /fr/cpp/add-attachment-to-pdf-document/
description: "Intégrer un document Word dans un PDF existant avec Aspose.PDF for C++ et utiliser son nom de fichier comme clé de la collection."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Joindre un document Word à un PDF en C++"
Abstract: "Créez une spécification de fichier avec un chemin et une description. Ajoutez-la à la collection de fichiers intégrés, puis enregistrez le PDF mis à jour."
---

Pour joindre un fichier à un PDF, ajoutez-le à la collection de fichiers intégrés du document. Indiquez le chemin du PDF d’origine dans `inputFile` et celui du nouveau PDF dans `outputFile`.

L’exemple suivant joint `sample_word.docx` à un PDF existant. Placez le document Word dans le même répertoire que le PDF d’entrée.

1. Ouvrez `inputFile` avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Utilisez [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) pour trouver le répertoire du PDF d'entrée. Ajoutez `sample_word.docx` avec [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/).
1. Créez un objet [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) avec le chemin du document Word et une description.
1. Récupérez la collection [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) avec [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). Appelez [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) avec le nom renvoyé par [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) comme clé et la spécification du fichier comme valeur.
1. Enregistrez le PDF mis à jour vers `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## Articles connexes sur les pièces jointes

- [Gérer les pièces jointes des PDF](/pdf/fr/cpp/attachments/)
- [Extraire les pièces jointes d’un PDF](/pdf/fr/cpp/extract-attachment/)
- [Supprimer les pièces jointes d’un PDF](/pdf/fr/cpp/removing-attachment-from-an-existing-pdf/)
- [Créer et gérer des porte-documents PDF](/pdf/fr/cpp/portfolio/)
