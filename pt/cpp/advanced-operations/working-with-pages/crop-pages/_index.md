---
title: Cortar páginas de PDF em C++
linktitle: Cortar páginas
type: docs
weight: 40
url: /pt/cpp/crop-pages/
description: Alterar caixas de página de PDF ou cortar a primeira página até sua primeira posição detectada de imagem usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Definir caixas de página de PDF e cortar até os limites da imagem em C++
Abstract: Aprenda como alterar caixas de página de PDF para um retângulo fornecido com Aspose.PDF for C++. Outro exemplo corta a primeira página até os limites de sua primeira posição detectada de imagem.
---

Alterar caixas de página de PDF ou cortar a primeira página até sua primeira posição detectada de imagem usando Aspose.PDF for C++.

## Definir as caixas de página como um retângulo

O exemplo mantém a MediaBox inalterada. As alterações nas caixas de página afetam as regiões visíveis ou de produção e não removem o conteúdo fora das caixas.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) usando as coordenadas fornecidas.
1. Defina CropBox, TrimBox, ArtBox e BleedBox na primeira [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## Recortar para o primeiro posicionamento de imagem

Este comando recorta apenas para o primeiro posicionamento de imagem; ele não calcula uma caixa delimitadora para todo o texto, imagens ou outro conteúdo.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) e processar a página 1.
1. Se um posicionamento de imagem existir, atribuir seu retângulo à [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox da primeira página.
1. Caso contrário, exibir uma mensagem indicando que nenhuma imagem foi encontrada.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
