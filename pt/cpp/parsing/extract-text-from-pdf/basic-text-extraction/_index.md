---
title: Extração básica de texto em C++
linktitle: Extração básica de texto
type: docs
weight: 10
url: /pt/cpp/basic-text-extraction/
description: Extraia texto de todas as páginas, da primeira página ou de parágrafos detectados usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraia o texto de documento, página e parágrafo do PDF em C++
Abstract: Saiba como extrair texto de todas as páginas do PDF ou de uma página selecionada usando TextAbsorber no Aspose.PDF for C++. Utilize o ParagraphAbsorber para inspecionar os parágrafos detectados e coletar seu texto.
---

Extraia texto de todas as páginas, da primeira página ou de parágrafos detectados usando Aspose.PDF for C++.

## Extrair texto de todas as páginas

Coletar o texto do documento em um único arquivo de saída.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Passe o absorvedor para o método Accept() da coleção de páginas.
1. Leia a propriedade Text do absorvedor.
1. Escreva o texto extraído no arquivo de saída.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
