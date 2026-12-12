---
title: Criar documento PDF programaticamente
linktitle: Criar PDF
type: docs
weight: 10
url: /pt/cpp/create-document/
description: Criar um documento PDF em C++, adicionar uma página e texto, e salvá-lo usando Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gerar uma Página PDF com Texto em C++
Abstract: Aprenda como criar um documento PDF, adicionar uma página e inserir um TextFragment com Aspose.PDF for C++. O exemplo salva um documento de uma única página contendo o texto “Hello World!”.
---

Criar arquivos PDF programaticamente para relatórios, faturas e outros documentos gerados.

## Criar um PDF com texto

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). vazio.
1. Adicione uma página ao documento com [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contendo Hello World!.
1. Adicione o fragmento de texto à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
