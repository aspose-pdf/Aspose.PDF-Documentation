---
title: Adicionar carimbos de imagem ao PDF em C++
linktitle: Carimbos de Imagem
type: docs
weight: 100
url: /pt/cpp/image-stamps-in-pdf-page/
description: Adicionar carimbos de imagem com configurações de posição, tamanho, rotação, opacidade ou qualidade e adicionar uma imagem de fundo em uma caixa flutuante usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Posicionar e Estilizar Carimbos de Imagem do PDF em C++
Abstract: Saiba como configurar a posição, dimensões, rotação, opacidade e qualidade dos carimbos de imagem com Aspose.PDF for C++. Os exemplos também adicionam uma imagem de fundo por meio de uma caixa flutuante.
---

Adicionar carimbos de imagem com configurações de posição, tamanho, rotação, opacidade ou qualidade e adicionar uma imagem de fundo em uma caixa flutuante usando Aspose.PDF for C++.

## Adicionar uma estampa de imagem posicionada

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) a partir de imageFile.
1. Defina o modo de plano de fundo, posição, dimensões, rotação e opacidade.
1. Chame [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) na página 1.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Definir qualidade do carimbo de imagem

A configuração de baixa qualidade pode afetar a aparência da imagem. Revise a saída salva.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) a partir de imageFile.
1. Defina qualidade como 10.
1. Chame [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) na página 1.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Adicionar uma imagem de fundo em caixa flutuante

Isso adiciona uma caixa flutuante baseada em parágrafo em vez de chamar AddStamp().

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione a página 1 e criar uma [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de tamanho 200 por 100.
1. Configure posição, alinhamento, texto e borda.
1. Crie um [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) e atribua-o como BackgroundImage.
1. Defina a cor de fundo e adicione a caixa aos parágrafos da página.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
