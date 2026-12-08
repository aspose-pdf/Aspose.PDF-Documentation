---
title: Inspecione as propriedades da página PDF em C++
linktitle: Obter e Definir Propriedades da Página
type: docs
weight: 70
url: /pt/cpp/get-and-set-page-properties/
description: Inspeccione contagens de páginas, caixas de página, rotação e tipos de cor, e calcule a contagem de páginas de um documento gerado antes de salvá-lo com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ler Caixas de Página, Rotação, Contagens e Cores PDF em C++
Abstract: Saiba como inspecionar caixas de página, rotação, contagens de páginas e tipos de cor com Aspose.PDF for C++. Os exemplos também calculam a contagem de páginas de um documento gerado antes de salvá-lo.
---

Inspeccione contagens de páginas, caixas de página, rotação e tipos de cor, e calcule a contagem de páginas de um documento gerado antes de salvá-lo com Aspose.PDF for C++.

## Inspecionar caixas de página e rotação

O exemplo usa vinculações estruturadas do C++17. Para alterações nas propriedades da página, consulte os guias de tamanho de página, recorte e rotação nesta seção.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Leia ArtBox, BleedBox, CropBox, MediaBox, TrimBox e Rect.
1. Imprima o tamanho e as coordenadas de cada [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Imprima o número da página e a rotação.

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

## Ler a contagem de páginas

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Leia contagem de [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Imprima a contagem de páginas.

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

## Calcule a contagem de páginas antes de salvar

Isso cria um documento na memória e não exige um PDF de entrada nem salva um arquivo de saída.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Adicione 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) parágrafos.
1. Chame [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) para organizar o conteúdo gerado.
1. Leia e imprima a contagem de [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).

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

## Inspecionar os tipos de cor da página

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere por cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Leia ColorType e compare-o com a enumeração [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/).
1. Imprima a classificação para cada página.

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
