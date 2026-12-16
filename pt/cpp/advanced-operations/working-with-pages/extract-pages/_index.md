---
title: Extrair páginas do PDF em C++
linktitle: Extrair Páginas
type: docs
weight: 60
url: /pt/cpp/extract-pages/
description: Copiar páginas selecionadas do PDF para um novo documento, mantendo o arquivo de entrada, utilizando o Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copiar páginas selecionadas do PDF para documentos separados em C++
Abstract: Saiba como extrair uma ou várias páginas do PDF para um novo documento utilizando o Aspose.PDF for C++. Os exemplos copiam as páginas selecionadas, mantendo o arquivo de entrada.
---

Copiar páginas selecionadas do PDF para um novo documento, mantendo o arquivo de entrada, utilizando o Aspose.PDF for C++.

## Extrair uma única página

O PDF de entrada deve conter a página 2. O documento de origem não é modificado.

1. Abra o PDF de entrada e crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de saída.
1. Chame [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para copiar a página 2 para o documento de saída.
1. Salve a saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## Extrair várias páginas

O PDF de entrada deve conter pelo menos três páginas.

1. Abra o PDF de entrada e crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de saída.
1. Crie um array contendo os números das páginas 2 e 3.
1. Chame [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para cada página selecionada, na ordem fornecida.
1. Salve a saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
