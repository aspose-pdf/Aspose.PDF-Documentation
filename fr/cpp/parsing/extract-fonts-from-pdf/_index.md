---
title: Inspecter les polices dans PDF en C++
linktitle: Extraire les polices à partir de PDF
type: docs
weight: 30
url: /fr/cpp/extract-fonts-from-pdf/
description: Lister les noms des polices utilisées dans un document PDF à l’aide d’Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lister les noms des polices utilisées dans des documents PDF en C++
Abstract: Découvrez comment extraire la collection de polices d’un document PDF à l’aide d’Aspose.PDF for C++. Utilisez GetAllFonts() et FontName pour lister les noms de polices sans exporter les fichiers de police intégrés.
---

Lister les polices utilisées dans un document PDF à l’aide d’Aspose.PDF for C++.

## Liste des noms de police du document

Inspectez la collection de polices du document et affichez le nom de chaque police.

L’exemple répertorie les noms de police ; il n’enregistre pas les fichiers de police intégrés.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez GetAllFonts() via les utilitaires de police du document.
1. Parcourez les objets [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) et lisez la propriété FontName.
1. Imprimez chaque nom de police.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
