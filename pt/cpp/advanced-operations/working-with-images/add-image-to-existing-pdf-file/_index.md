---
title: Adicionar imagens ao PDF em C++
linktitle: Adicionar Imagens
type: docs
weight: 10
url: /pt/cpp/add-image-to-existing-pdf-file/
description: Criar PDFs contendo imagens usando um retângulo de página, operadores de desenho, compressão Flate ou texto alternativo com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inserir Imagens em Novas Páginas de PDF com C++
Abstract: Aprenda a criar páginas de PDF contendo imagens com Aspose.PDF for C++. Os exemplos utilizam retângulos de página, operadores de desenho, compressão Flate e uma tentativa de atribuir texto alternativo.
---

Criar PDFs contendo imagens usando um retângulo de página, operadores de desenho, compressão Flate ou texto alternativo com Aspose.PDF for C++.

## Adicionar uma imagem a uma nova página

Nestes quatro exemplos, inputFile é um arquivo de imagem e a saída é um PDF recém-criado.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página.
1. Defina um [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) com coordenadas (20, 730, 120, 830).
1. Chame [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) no [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) com o caminho da imagem de entrada e o retângulo.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## Desenhar uma imagem com operadores PDF

A matriz dimensiona a imagem para a largura da página e a centraliza verticalmente. Uma imagem alta pode ultrapassar os limites da página.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e abra o fluxo da imagem de entrada.
1. Adicione uma página e defina seu tamanho como 842 por 595 pontos.
1. Adicione o fluxo ao [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) e mantenha o nome do recurso retornado.
1. Calcule a altura de uma imagem com largura de página a partir da razão de aspecto em pixels do [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Adicione os operadores [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), e [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) ao conteúdo da página.
1. Encerrar o fluxo de imagem.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Adicionar uma imagem com compressão Flate

A matriz quadrada fixa pode alterar a proporção exibida de uma imagem não quadrada.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/),, abrir o fluxo de imagem e adicionar uma página.
1. Adicione a imagem ao [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) com [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) definido como Flate.
1. Adicione [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) e uma [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) dimensionando a imagem para 600 por 600 pontos.
1. Desenhe o recurso nomeado com [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) e restaure o estado gráfico com [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Encerrar o fluxo de imagem.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Adicionar texto alternativo a uma imagem

O exemplo tenta definir texto alternativo e informa se o processo foi bem-sucedido. Ele não valida a conformidade com PDF/UA. Use uma versão do SDK que expõe TrySetAlternativeText().

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página com tamanho de 842 por 595 pontos.
1. Chame [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) no [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) usando um retângulo que cubra a página.
1. Selecione o primeiro recurso [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) e chame [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) com a descrição e a página.
1. Imprima o sinalizador de sucesso retornado.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
