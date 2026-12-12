---
title: Rotacionar Texto PDF em C++
linktitle: Rotacionar Texto
type: docs
weight: 50
url: /pt/cpp/rotate-text-inside-pdf/
description: Rotacionar fragmentos individuais de texto PDF e parágrafos completos utilizando TextBuilder e parágrafos de página em C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Controlar a rotação de fragmentos de texto PDF e parágrafos em C++
Abstract: Criar texto PDF rotacionado utilizando TextFragmentState e TextParagraph. Comparar fragmentos posicionados, linhas de parágrafos rotacionadas individualmente, fluxo de parágrafos de página e rotação de parágrafos multilinha completos.
---

Aplicar rotação a um fragmento por meio de seu TextState ou rotacionar um TextParagraph completo. Esses exemplos geram novos documentos com texto rotacionado; eles não rotacionam texto existente em um PDF de entrada.

## Antes de começar

Configure um projeto C++ com Aspose.PDF for C++ e aplique sua licença, se disponível. Os trechos são funções independentes adaptadas dos exemplos fornecidos: a declaração do projeto de exemplo e a qualificação de namespace foram removidas, enquanto as operações de PDF foram preservadas. Inclua os cabeçalhos indicados com cada função e chame-a a partir do seu aplicativo. Funções auxiliares, quando necessárias, são incluídas no mesmo bloco.

Passe o caminho de destino do PDF como `outputFile`. A maioria das funções cria seu próprio texto e não utiliza `inputFile`; as exceções que leem texto, imagens ou fontes são descritas abaixo. Certifique-se de que as fontes nomeadas em cada exemplo estejam disponíveis.

As APIs principais utilizadas aqui são [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).

## Girar fragmentos de texto

### Girar fragmentos posicionados com TextBuilder

Crie três fragmentos em diferentes posições horizontais. Deixe o primeiro não rotacionado e rotacione os dois seguintes em 45 e 90 graus, depois anexe cada um com TextBuilder.

1. Crie uma página e defina as posições e fontes de três fragmentos de texto.
1. Mantenha o primeiro fragmento não rotacionado e defina as rotações dos outros fragmentos como 45 e 90 graus.
1. Anexe cada fragmento com [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### Rotacione linhas individuais de parágrafos

Anexar três fragmentos a um parágrafo em (200, 600). Rotacionar o primeiro fragmento em 45 graus e o terceiro em -45 graus, mantendo o fragmento do meio não rotacionado.

1. Crie uma página e posicionar um [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) em (200, 600).
1. Rotacionar o primeiro e o terceiro fragmentos em 45 e -45 graus e deixar o fragmento do meio não rotacionado.
1. Anexe os três fragmentos como linhas e adicionar o parágrafo com [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### Rotacionar fragmentos no fluxo de parágrafos da página

Adicione três fragmentos diretamente aos parágrafos da página. Deixe o primeiro não rotacionado e defina rotações de 315 e 270 graus nos outros dois.

1. Crie um [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e estilize três fragmentos de texto.
1. Mantenha o primeiro fragmento não rotacionado e defina as rotações dos outros como 315 e 270 graus.
1. Adicione os fragmentos diretamente aos parágrafos da página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## Rotacione parágrafos inteiros

### Rotacionar parágrafos de várias linhas

Usar o helper rotatedLine incluído para criar três linhas estilizadas por parágrafo. Desenhar quatro parágrafos em (200, 600), rotacionados em 45, 135, 225 e 315 graus.

1. Crie uma página e usar `rotatedLine()` para construir fragmentos de texto estilizados.
1. Crie quatro parágrafos em (200, 600) com rotações de 45, 135, 225 e 315 graus.
1. Acrescentar três linhas a cada parágrafo e adicionar os parágrafos com [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## Tópicos relacionados de texto

- [Trabalhando com texto](/pdf/pt/cpp/working-with-text/)
- [Adicionar texto ao PDF em C++](/pdf/pt/cpp/add-text-to-pdf-file/)
- [Adicionar dicas de ferramentas ao texto do PDF em C++](/pdf/pt/cpp/pdf-tooltip/)
- [Usar FloatingBox para layout do PDF em C++](/pdf/pt/cpp/floating-box/)
- [Substituir texto no PDF com C++](/pdf/pt/cpp/replace-text-in-pdf/)
- [Buscar e Extrair Texto em PDF em C++](/pdf/pt/cpp/search-and-get-text-from-pdf/)
- [Formatar Texto em PDF em C++](/pdf/pt/cpp/text-formatting-inside-pdf/)

Para tipos e membros adicionais, consulte a [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
