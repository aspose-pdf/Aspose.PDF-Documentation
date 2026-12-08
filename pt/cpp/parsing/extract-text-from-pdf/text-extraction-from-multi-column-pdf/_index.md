---
title: Extrair texto de PDFs de múltiplas colunas em C++
linktitle: Extração de Texto de PDFs de Múltiplas Colunas
type: docs
weight: 30
url: /pt/cpp/text-extraction-from-multi-column-pdf/
description: Explore a redução do tamanho da fonte e as configurações de escala de extração para texto em layouts de múltiplas colunas PDF com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajustar a Extração de Texto para Layouts de PDF de Múltiplas Colunas em C++
Abstract: Explore a redução do tamanho da fonte e a formatação Pura com um fator de escala para extração de texto PDF em Aspose.PDF for C++. Os exemplos mostram ambas as abordagens, mas a ordem de extração deve ser revisada para cada documento de entrada.
---

## Extrair texto após reduzir os tamanhos de fonte

Ajuste os tamanhos de fragmentos de texto na memória antes de extrair o texto de um documento recarregado.

Esta técnica altera o documento intermediário. Revise a ordem de extração para a sua entrada; o exemplo não garante a ordenação correta das colunas.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) e processe todas as páginas.
1. Multiplique o tamanho da fonte de cada fragmento por reduceRatio.
1. Salve o documento modificado em um fluxo de memória com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Recarregue o documento a partir do fluxo e processe-o com [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Escreva o texto extraído no arquivo de saída.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## Extrair texto com um fator de escala

Configure o formato de texto puro e um fator de escala sem editar explicitamente os fragmentos de texto.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) e [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) com formatação pura.
1. Defina ScaleFactor como reductionRatio e atribua as opções de extração.
1. Processar todas as páginas.
1. Escreva o texto extraído no arquivo de saída.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
