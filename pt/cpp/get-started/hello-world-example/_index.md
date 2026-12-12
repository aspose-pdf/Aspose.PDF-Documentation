---
title: Crie um PDF Hello World em C++
linktitle: Exemplo Hello World
type: docs
weight: 20
url: /pt/cpp/hello-world-example/
description: Aprenda a criar um PDF em C++ com Aspose.PDF, a adicionar o texto estilizado “Hello, world!” em coordenadas exatas e a salvar o documento.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exemplo passo a passo de texto em PDF em C++
Abstract: Crie uma página PDF e adicione um TextFragment estilizado em coordenadas explícitas com Aspose.PDF for C++. O exemplo aplica a fonte Times New Roman, tamanho de fonte de 12 pontos, texto amarelo e fundo azul antes de salvar o documento.
---

Este tutorial mostra como criar um documento PDF em C++ usando a biblioteca Aspose.PDF for C++. O exemplo completo cria uma página, adiciona o texto “Hello, world!” nas coordenadas (100, 600), aplica a fonte Times New Roman, tamanho 12, e salva o resultado em um arquivo PDF.

Use este exemplo como ponto de partida para gerar PDFs em aplicativos de desktop, de console e de servidor. Ele também demonstra o fluxo de trabalho básico para posicionar texto e alterar as propriedades da fonte e do plano de fundo.

## Pré-requisitos

- Configure os cabeçalhos e as bibliotecas do SDK do Aspose.PDF for C++ no projeto C++.
- Torne o Times New Roman disponível no ambiente em que o aplicativo é executado.
- Prepare um caminho de arquivo gravável para o PDF de saída.

Para instruções de configuração do projeto, consulte [Instalar Aspose.PDF for C++](/pdf/pt/cpp/installation/).

## Criar o PDF

A função `SimpleExample` executa as seguintes etapas:

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Adicione uma nova página com [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Crie um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) com o texto "Hello, world!".
1. Defina a localização do fragmento em (100, 600) usando [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Defina o tamanho da fonte para 12 e encontre a fonte Times New Roman usando [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) em [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Use [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/) para definir o fundo em azul e o texto em amarelo.
1. Crie um [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) para a página e anexe o texto com [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Salve o documento em `outputFile` usando [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## Exemplo de código C++

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## Executar e verificar

Passe um caminho de saída gravável para `SimpleExample(outputFile)`, execute o aplicativo e abra o PDF gerado. Confirme que "Hello, world!" apareça no local solicitado e que as cores do texto e do fundo correspondam aos valores configurados.

## Próximas etapas

- [Crie um PDF com uma imagem, texto e tabela](/pdf/pt/cpp/complex-pdf-example/) que combine múltiplos tipos de conteúdo em um único documento.
- [Crie documentos PDF em C++](/pdf/pt/cpp/working-with-documents/) para explorar opções adicionais para a criação de documentos.
