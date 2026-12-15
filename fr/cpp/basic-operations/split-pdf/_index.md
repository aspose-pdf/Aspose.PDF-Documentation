---
title: Fractionner les fichiers PDF en C++
linktitle: Fractionner les fichiers PDF
type: docs
weight: 60
url: /fr/cpp/split-pdf/
description: Fractionner un PDF en fichiers individuels à une seule page en C++ à l’aide de Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter chaque page PDF dans un fichier séparé en C++
Abstract: Découvrez comment fractionner un PDF en documents individuels d’une seule page à l’aide d’Aspose.PDF for C++++. Copiez chaque page source dans un nouveau document et enregistrez-le avec un nom de fichier unique, tout en signalant les erreurs de page tout au long du traitement.
---

Exporter chaque page d’un PDF vers son propre fichier afin de l’examiner ou de le traiter ultérieurement.

## Découper un PDF en fichiers d'une seule page

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itérer au sein du [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), en commençant à l'index 1.
1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vide pour chaque page.
1. Copiez la page source dans le nouveau document à l’aide de [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Enregistrez chaque document avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) en utilisant un nom unique tel que page_1.pdf.
1. Signaler toutes les erreurs de traitement de page et continuer avec les pages restantes.

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
