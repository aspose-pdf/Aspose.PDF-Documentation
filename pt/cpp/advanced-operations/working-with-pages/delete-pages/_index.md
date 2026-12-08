---
title: Excluir páginas PDF em C++
linktitle: Excluir Páginas
type: docs
weight: 50
url: /pt/cpp/delete-pages/
description: Remover uma página ou um conjunto selecionado de páginas de um documento PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remover uma única página ou várias páginas de PDFs em C++
Abstract: Aprenda como excluir uma página PDF ou um conjunto selecionado de páginas com Aspose.PDF for C++. Salve o documento modificado após remover as páginas especificadas.
---

Remover uma página ou um conjunto selecionado de páginas de um documento PDF usando Aspose.PDF for C++.

## Excluir uma única página

O PDF de entrada deve conter a página 2.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) em [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para a página 2.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## Excluir múltiplas páginas

O PDF de entrada deve conter pelo menos quatro páginas.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um array contendo os números das páginas 2, 3 e 4.
1. Passe o array para [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) em [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
