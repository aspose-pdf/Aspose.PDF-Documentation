---
title: Extrair imagens do PDF em C++
linktitle: Extrair Imagens do PDF
type: docs
weight: 20
url: /pt/cpp/extract-images-from-the-pdf-file/
description: Salvar um recurso de imagem embutido de uma página PDF como JPEG usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Salvar uma Imagem PDF Embutida como JPEG em C++
Abstract: Aprenda como acessar o primeiro recurso de imagem na primeira página PDF com Aspose.PDF for C++. O exemplo salva essa XImage em um fluxo de saída usando codificação JPEG.
---

Salvar um recurso de imagem embutido de uma página PDF como JPEG usando Aspose.PDF for C++.

## Extrair a primeira imagem da página 1

Exporte uma imagem da coleção de recursos da primeira página.

A entrada deve conter a página 1 e pelo menos um recurso de imagem nela. O exemplo não itera sobre todas as imagens.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione a página 1 e recupere seu primeiro recurso [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Abra um fluxo de saída gravável.
1. Salve a imagem usando a codificação JPEG.
1. Feche o fluxo.

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
