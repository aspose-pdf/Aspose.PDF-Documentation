---
title: "Supprimer les pièces jointes d’un PDF en C++"
linktitle: "Supprimer les pièces jointes d’un PDF"
type: docs
weight: 30
url: /fr/cpp/removing-attachment-from-an-existing-pdf/
description: "Supprimer un fichier intégré par sa clé de collection ou supprimer tous les fichiers intégrés d'un PDF avec Aspose.PDF for C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Supprimer un ou tous les fichiers intégrés d'un PDF en C++"
Abstract: "Utilisez DeleteByKey pour supprimer une entrée de la collection de fichiers intégrés. Pour vider la collection, appelez Delete sans argument, puis enregistrez le PDF."
---

Pour conserver le PDF d’origine, indiquez son chemin dans `inputFile` et un chemin différent dans `outputFile`.

## Supprimer une pièce jointe par sa clé

Utilisez la clé fournie lors de l'ajout du fichier. Elle peut différer du nom de fichier retourné par [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. Ouvrez `inputFile` avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) pour accéder à la collection [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) du document.
1. Passez `rfc822.txt` à [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) pour supprimer l'entrée avec cette clé.
1. Enregistrez le PDF mis à jour dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## Supprimer tous les fichiers intégrés

1. Ouvrez `inputFile` avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) pour accéder à la collection [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) du document.
1. Appelez [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) sans arguments pour supprimer chaque entrée de la collection.
1. Enregistrez le PDF mis à jour dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## Articles connexes sur les pièces jointes

- [Gérer les pièces jointes des PDF](/pdf/fr/cpp/attachments/)
- [Ajouter une pièce jointe à un PDF](/pdf/fr/cpp/add-attachment-to-pdf-document/)
- [Extraire les pièces jointes d’un PDF](/pdf/fr/cpp/extract-attachment/)
- [Créer et gérer des porte-documents PDF](/pdf/fr/cpp/portfolio/)
