---
title: Fusionner des fichiers PDF en C++
linktitle: Fusionner des fichiers PDF
type: docs
weight: 50
url: /fr/cpp/merge-pdf/
description: Combiner deux fichiers PDF en un seul document en C++ en ajoutant les pages avec Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combiner deux documents PDF en ajoutant les pages en C++
Abstract: Découvrez comment fusionner deux fichiers PDF avec Aspose.PDF for C++. Ouvrez les deux documents, ajoutez les pages du deuxième document à la fin du premier, puis enregistrez le fichier PDF combiné.
---

Combiner des fichiers PDF liés en un seul document en ajoutant leurs collections de pages.

## Fusionner deux documents PDF

1. Ouvrez les deux fichiers d'entrée en tant qu'objets [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajouter les pages du second document à la fin du premier à l'aide de [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Enregistrez le résultat à l'aide de [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
