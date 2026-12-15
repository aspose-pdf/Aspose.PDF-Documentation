---
title: Importation et exportation d'annotations en C++
linktitle: Importation et exportation d'annotations
type: docs
weight: 80
url: /fr/cpp/import-export-annotations/
description: Copier les annotations de la première page d'un PDF vers un nouveau document PDF à l'aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transfert d'annotations PDF entre documents en C++
Abstract: Découvrez comment copier les annotations de la première page d'un PDF existant vers un nouveau document PDF à l'aide d’Aspose.PDF for C++++. L'exemple crée une page de destination, ajoute chaque annotation source à l'aide de AnnotationCollection::Add, puis enregistre le résultat.
---

Aspose.PDF for C++ vous permet de transférer des annotations entre des documents PDF via la collection d'annotations de la page. L'exemple suivant copie les annotations de la première page d'un PDF existant vers une page d'un nouveau document.

## Copier les annotations d’un PDF vers un autre

La fonction ImportExport accepte le chemin du PDF source et le chemin du PDF de sortie. Elle crée une page de destination vierge et copie les annotations sources à l’aide de Add(annot, true). L’argument true indique que l’annotation doit être copiée et non déplacée.

Cet exemple ne transfère que les annotations. Le texte, les images et le reste du contenu de la page source ne sont pas copiés. Le PDF d’entrée doit contenir au moins une page.

1. Ouvrez le PDF source avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destination.
1. Ajoutez une [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) au document de destination avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Obtenez la première page source via [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Parcourez la collection de pages sources [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Copiez chaque annotation sur la page de destination à l’aide de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/),, en passant true comme argument isCopy.
1. Enregistrez le PDF de destination à l’aide de [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

}
```
