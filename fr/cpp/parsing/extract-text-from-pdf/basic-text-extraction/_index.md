---
title: Extraction de texte basique en C++
linktitle: Extraction de texte basique
type: docs
weight: 10
url: /fr/cpp/basic-text-extraction/
description: Extraire le texte de toutes les pages, de la première page ou des paragraphes détectés à l’aide d’Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraire le texte des pages, de la première page ou des paragraphes d’un document PDF en C++
Abstract: Découvrez comment extraire le texte de toutes les pages d’un PDF ou d’une page sélectionnée à l’aide de TextAbsorber dans Aspose.PDF for C++. Utilisez ParagraphAbsorber pour inspecter les paragraphes détectés et en extraire le texte.
---

Extraire le texte de toutes les pages, de la première page ou des paragraphes détectés à l’aide d’Aspose.PDF for C++.

## Extraire le texte de toutes les pages

Collecter le texte du document dans un fichier de sortie unique.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Transmettez l’absorbeur à la méthode Accept() de la collection de pages.
1. Lisez la propriété Text de l’absorbeur.
1. Écrivez le texte extrait dans le fichier de sortie.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
