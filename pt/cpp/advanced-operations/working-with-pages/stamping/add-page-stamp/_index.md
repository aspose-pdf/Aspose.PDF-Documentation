---
title: Adicionar carimbos de página PDF em C++
linktitle: Carimbos de Página
type: docs
weight: 130
url: /pt/cpp/page-stamps-in-the-pdf-file/
description: Utilize a primeira página de outro PDF como um carimbo de fundo na primeira página de um PDF de destino com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Sobrepor uma Página de Origem PDF como Fundo em C++
Abstract: Saiba como utilizar o PdfPageStamp para sobrepor a primeira página de outro PDF na primeira página de um documento de destino com Aspose.PDF for C++. O carimbo utiliza o modo de fundo e adiciona conteúdo da página sem inserir uma nova página.
---

Utilize a primeira página de outro PDF como um carimbo de fundo na primeira página de um PDF de destino com Aspose.PDF for C++.

## Carimbar uma página de outro PDF

Ambos os PDFs devem conter pelo menos uma página. Isso sobrepõe o conteúdo da página em vez de adicionar outra página ao documento de destino.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) a partir do arquivo pageStampFile e da página de origem número 1.
1. Habilite o modo em segundo plano.
1. Chame [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) na página de destino número 1.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
