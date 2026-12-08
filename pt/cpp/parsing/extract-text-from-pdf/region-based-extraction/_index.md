---
title: Extração de texto baseada em região no C++
linktitle: Extração Baseada em Região
type: docs
weight: 20
url: /pt/cpp/region-based-extraction/
description: Extraia texto de um retângulo de página e inspecione o exemplo de geometria de parágrafo fornecido usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraia o Texto do PDF Dentro de um Retângulo de Página no C++
Abstract: Saiba como restringir a extração de texto do PDF a um retângulo em uma página selecionada com o Aspose.PDF for C++. Configure TextSearchOptions e LimitToPageBounds, e em seguida use o TextAbsorber para gravar o texto da região em um arquivo.
---

## Extrair texto de um retângulo

Limitar extração a uma região fornecida em uma página selecionada.

Fornecer um número de página válido e um retângulo no sistema de coordenadas da página.

1. Abra o PDF fornecido como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) e um [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) usando o [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/). fornecido.
1. Habilitar LimitToPageBounds e atribuir as opções de busca.
1. Selecione pageNumber e chamar Accept() com o absorvedor.
1. Grave o texto extraído no arquivo de saída.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
