---
title: "Créer et gérer des porte-documents PDF en C++"
linktitle: "Créer et gérer des porte-documents PDF"
type: docs
weight: 20
url: /fr/cpp/portfolio/
description: "Créez un porte-documents PDF à partir de fichiers Excel, Word et PNG ou supprimez tous les fichiers d'un porte-documents existant en C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Regrouper des fichiers dans un porte-documents PDF en C++"
Abstract: "Créez une collection et ajoutez une spécification de fichier avec une description pour chaque fichier source. Apprenez comment supprimer tous les fichiers d'un porte-documents existant et enregistrer le résultat."
---

Un porte-documents PDF regroupe les fichiers liés dans un seul PDF tout en préservant leurs formats originaux. Utilisez [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) pour créer un porte-documents ou supprimer son contenu.

## Créer un porte-documents PDF

Placez `sample_excel.xlsx`, `sample_word.docx` et `sample_image.png` dans `inputDir` avant d'exécuter cet exemple.

1. Créez un objet [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide.
1. Créez un objet [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) et affectez-le au document avec [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. Pour chaque nom de fichier, utilisez [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) pour construire le chemin dans `inputDir` et créez un objet [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) à partir de ce chemin.
1. Définissez la description correspondante avec [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. Récupérez le porte-documents avec [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) et appelez [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) pour ajouter la spécification du fichier.
1. Après avoir ajouté les trois fichiers, enregistrez le porte-documents dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## Supprimer tous les fichiers d’un porte-documents PDF

Utilisez le porte-documents créé dans l'exemple précédent ou passez un autre porte-documents PDF en tant que `inputFile`.

1. Ouvrez le porte-documents avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) pour récupérer l’objet [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) du porte-documents.
1. Appelez [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) sans arguments pour supprimer tous les fichiers du porte-documents.
1. Enregistrez le PDF mis à jour dans `outputFile` avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## Articles connexes sur les pièces jointes

- [Gérer les pièces jointes des PDF](/pdf/fr/cpp/attachments/)
- [Ajouter une pièce jointe à un PDF](/pdf/fr/cpp/add-attachment-to-pdf-document/)
- [Extraire les pièces jointes d’un PDF](/pdf/fr/cpp/extract-attachment/)
- [Supprimer les pièces jointes d’un PDF](/pdf/fr/cpp/removing-attachment-from-an-existing-pdf/)
