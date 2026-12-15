---
title: Adicionar páginas PDF em C++
linktitle: Adicionar Páginas
type: docs
weight: 10
url: /pt/cpp/add-pages/
description: Adicionar páginas em branco, inserir uma página em uma posição específica ou copiar uma página de outro PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Anexar, Inserir e Copiar Páginas em PDFs em C++
Abstract: Aprenda como anexar uma página PDF em branco ou inseri-la em uma posição especificada com Aspose.PDF for C++. Um exemplo separado copia uma página de outro documento PDF.
---

Adicionar páginas em branco, inserir uma página em uma posição específica ou copiar uma página de outro PDF usando Aspose.PDF for C++.

## Adicionar uma página vazia no final

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) no documento [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## Inserir uma página vazia

Usar um PDF de entrada com pelo menos uma página.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) em [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) na posição 2.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## Copiar uma página de outro documento

A saída contém uma nova página de texto seguida pela página copiada.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) de saída e abra o PDF de entrada.
1. Adicione uma primeira página com uma [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Chame [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para anexar a página 1 do PDF de entrada.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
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

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
