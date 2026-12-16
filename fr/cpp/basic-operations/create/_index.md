---
title: Créer un document PDF par programmation
linktitle: Créer un PDF
type: docs
weight: 10
url: /fr/cpp/create-document/
description: Créer un document PDF en C++, ajouter une page et du texte, puis l’enregistrer à l’aide de Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Générer une page PDF contenant du texte en C++
Abstract: Découvrez comment créer un document PDF, ajouter une page et insérer une TextFragment à l’aide d’Aspose.PDF for C++++. L’exemple enregistre un document d’une seule page contenant le texte « Hello World! ».
---

Créer des fichiers PDF par programmation pour les rapports, les factures et d’autres documents générés.

## Créer un PDF avec du texte

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). vide.
1. Ajoutez une page au document avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contenant « Hello World! ».
1. Ajoutez le fragment de texte à la collection [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la page.
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
