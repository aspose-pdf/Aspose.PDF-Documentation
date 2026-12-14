---
title: Inspecter les propriétés de page PDF en C++
linktitle: Obtenir et définir les propriétés de page
type: docs
weight: 70
url: /fr/cpp/get-and-set-page-properties/
description: Inspection des nombres de pages, des boîtes de page, de la rotation et des types de couleurs, et calcul du nombre de pages d’un document généré avant l’enregistrement à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire les boîtes de page, la rotation, les nombres de pages et les couleurs PDF en C++
Abstract: Découvrez comment inspecter les boîtes de page, la rotation, les nombres de pages et les types de couleurs à l’aide d’Aspose.PDF for C++++. Les exemples permettent également de calculer le nombre de pages d’un document généré avant l’enregistrement.
---

Inspection des nombres de pages, des boîtes de page, de la rotation et des types de couleurs, et calcul du nombre de pages d’un document généré avant l’enregistrement à l’aide d’Aspose.PDF for C++++.

## Inspecter les boîtes de page et la rotation

L'exemple utilise les liaisons structurées de C++17. Pour les modifications des propriétés de page, reportez-vous aux guides sur la taille de page, le rognage et la rotation dans cette section.

1. Ouvrez le PDF d'entrée comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez la première [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Lisez ArtBox, BleedBox, CropBox, MediaBox, TrimBox et Rect.
1. Affichez la taille et les coordonnées de chaque [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Imprimez le numéro de page et la rotation.

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## Lire le nombre de pages

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lisez le nombre à partir de [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Imprimez le nombre de pages.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## Calculer le nombre de pages avant l'enregistrement

Cela crée un document en mémoire et ne nécessite pas de fichier PDF en entrée ni d'enregistrer un fichier de sortie.

1. Créez un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et ajoutez une page.
1. Ajoutez 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) paragraphes.
1. Appelez [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) pour disposer le contenu généré.
1. Lisez et imprimez le nombre d’[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## Inspectez les types de couleur des pages

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itérer à travers chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Lisez le ColorType et le comparer avec l'énumération [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/).
1. Affichez la classification pour chaque page.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
