---
title: Extrair imagens de PDF em C++
linktitle: Extrair Imagens
type: docs
weight: 30
url: /pt/cpp/extract-images-from-pdf-file/
description: Salvar uma imagem PDF embutida, extrair imagens cujas posições estejam em uma região e ler o texto alternativo da imagem usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar Imagens de PDF e Ler o Texto Alternativo em C++
Abstract: Aprenda como salvar uma imagem PDF embutida e filtrar as posições das imagens por uma região da página usando Aspose.PDF for C++. Um exemplo separado lê o texto alternativo e exibe o primeiro item retornado para cada posição detectada.
---

Salvar uma imagem PDF embutida, extrair imagens cujas posições estejam em uma região e ler o texto alternativo da imagem usando Aspose.PDF for C++.

## Salvar a primeira imagem

A entrada deve conter pelo menos um recurso de imagem na página 1. Isso exporta uma imagem embutida, não uma página renderizada.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um fluxo de arquivo de saída.
1. Selecione o primeiro recurso [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) na página 1.
1. Chame [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) na imagem com o fluxo de saída.
1. Feche o fluxo.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## Extrair imagens colocadas dentro de uma região

Por exemplo, image_index.jpg torna-se image_1.jpg, image_2.jpg, e assim por diante. A função filtra os posicionamentos por seus retângulos e exporta as imagens incorporadas completas; ela não corta os pixels da imagem para a região.

1. Exigir um nome de arquivo de saída contendo o índice de texto literal.
1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite a página 1 com [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Crie uma região [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) de (0, 0) até (590, 590).
1. Verifique se ambos os cantos de placement inferior-esquerdo e superior-direito estão contidos na região.
1. Para cada [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/), correspondente, salve seu [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) em um fluxo de saída numerado.
1. Feche cada fluxo de saída.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## Ler o texto alternativo da imagem

O parâmetro outputFile não é utilizado: esta função escreve no console. Ela exibe apenas o primeiro item de texto alternativo retornado para cada placement. Utilize uma versão do SDK que expõe GetAlternativeText().

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite a página 1 com [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Itere pelos objetos [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) detectados.
1. Chame [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) em cada [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) com a página.
1. Imprima o primeiro item retornado, ou uma string vazia se nenhum for retornado.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
