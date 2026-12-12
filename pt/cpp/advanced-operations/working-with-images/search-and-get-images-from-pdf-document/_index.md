---
title: Inspecione imagens em PDF em C++
linktitle: Obter e Pesquisar Imagens
type: docs
weight: 50
url: /pt/cpp/search-and-get-images-from-pdf-document/
description: Inspeccionar dimensões, coordenadas, resolução, tipos de cor e transformações de desenho do posicionamento de imagens na primeira página PDF com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ler Geometria, Resolução e Tipos de Cor de Imagem em PDF em C++
Abstract: Aprenda como inspecionar coordenadas, dimensões, resolução e tipos de cor do posicionamento de imagens com Aspose.PDF for C++. Os exemplos também rastreiam matrizes de desenho para calcular os tamanhos de imagem exibidos e a resolução efetiva na primeira página.
---

Inspeccionar dimensões, coordenadas, resolução, tipos de cor e transformações de desenho do posicionamento de imagens na primeira página PDF com Aspose.PDF for C++.

## Ler os parâmetros de posicionamento da imagem

As dimensões e coordenadas de posicionamento estão em pontos do PDF, e não em pixels da imagem de origem. O parâmetro outputFile não é utilizado; os resultados são gravados no console.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite a página 1 com [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Iterar por cada [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Leia as [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) de largura, altura e coordenadas do canto inferior esquerdo do posicionamento.
1. Leia resolução horizontal e vertical e imprimir os resultados.

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## Contar os tipos de cores de posicionamento de imagens

Este comando conta os posicionamentos detectados, portanto, um recurso de imagem pode ser contado mais de uma vez. Os resultados em PretoEBranco e Indefinido estão incluídos no total, mas não em nenhum dos contadores de categoria. O parâmetro outputFile não é utilizado.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite a página 1 com [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Leia [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) de cada posicionamento [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Conte os valores de [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) Cinza e Rgb.
1. Imprima o total de contagens de posicionamento e as duas contagens de categorias.

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## Inspeira as matrizes de desenho e a resolução efetiva

Este exemplo inspecciona chamadas de imagens diretas no fluxo de conteúdo da primeira página. Ele não percorre recursivamente os XObjects de Formulário nem relata imagens embutidas. O parâmetro outputFile não é utilizado.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione a página 1 e recupere seu [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Inicialize uma pilha com uma identidade [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. Rastreie os operadores [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) e [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) e aplique as transformações [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/).
1. Para cada operador [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) que nomeie um recurso de imagem, calcule a largura e a altura exibidas a partir da matriz.
1. Pule resultados de tamanho zero e calcule a resolução como o tamanho em pixels multiplicado por 72 e dividido pelo tamanho exibido.
1. Imprima o nome do recurso, o tamanho exibido e a resolução efetiva.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
