---
title: "Substituir texto em PDF com C++"
linktitle: "Substituir texto"
type: docs
weight: 40
url: /pt/cpp/replace-text-in-pdf/
description: "Substituir texto e fontes do PDF, ajustar o layout da substituição e remover texto de documentos, páginas ou regiões utilizando C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Localizar, substituir, redimensionar e remover texto do PDF em C++"
Abstract: "Modificar conteúdo existente do PDF com TextFragmentAbsorber e TextReplaceOptions. Os exemplos abrangem substituição em todo o documento e por região, alterações de fonte, ajuste de encaixe da substituição e remoção de texto visível ou invisível."
---

Utilize o TextFragmentAbsorber para localizar o texto PDF existente e atualizar os fragmentos correspondentes. Configure as opções de substituição quando o novo texto precisar se adaptar a um retângulo diferente. Estes exemplos operam sobre o conteúdo textual, e não sobre texto embutido em imagens digitalizadas.

## Antes de começar

Configure um projeto C++ com Aspose.PDF for C++ e aplique sua licença, se disponível. Os trechos são funções independentes adaptadas dos exemplos fornecidos: a qualificação de namespace e o cabeçalho do projeto de exemplo foram removidos, enquanto as operações PDF foram preservadas. Inclua os cabeçalhos indicados em cada função e chame-a a partir da sua aplicação. Funções auxiliares, quando necessárias, são incluídas no mesmo bloco.

Passe o caminho PDF existente como `inputFile`. Os exemplos que acessam a página 2 exigem pelo menos duas páginas. Passe o caminho PDF de destino como `outputFile`.

As principais APIs utilizadas aqui são [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextReplaceOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) e [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).

## Substituir texto

### Substituir texto em todas as páginas

Pesquisar em todas as páginas pela frase literal PDF e substituir cada ocorrência por pdf, em seguida salvar o documento modificado.

1. Abra a entrada PDF como uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e criar uma [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para a frase literal `PDF`.
1. Visite todas as páginas e definir o texto de cada correspondência como `pdf`.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnAllPages(String inputFile, String outputFile)
{
    String searchPhrase = String(u"PDF");
    String replacePhrase = String(u"pdf");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        document->get_Pages()->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### Substituir texto em uma região de página

Na página 1 apenas, limite a busca por documento ao retângulo (300, 442, 500, 742) e substitua as ocorrências por DOC.

1. Abra a entrada PDF como uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e crie uma [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para `doc`.
1. Use [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) para limitar a busca a (300, 442, 500, 742) na página 1.
1. Defina o texto de cada fragmento correspondente como `DOC`.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextInParticularPageRegion(String inputFile, String outputFile)
{
    String searchPhrase = String(u"doc");
    String replacePhrase = String(u"DOC");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        absorber->get_TextSearchOptions()->set_LimitToPageBounds(true);
        absorber->get_TextSearchOptions()->set_Rectangle(
            MakeObject<Aspose::Pdf::Rectangle>(300, 442, 500, 742, true));
        document->get_Pages()->idx_get(1)->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### Ajuste a largura da substituição sem definir o tamanho da fonte

Pegue o primeiro fragmento na página 1, mova a borda esquerda do retângulo para dentro em 50 pontos e a borda direita para dentro em 50 pontos, e duplique seu texto. O exemplo utiliza AdjustSpaceWidth e não altera explicitamente o tamanho da fonte.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e use o [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para obter o primeiro fragmento de texto na página 1.
1. Mova ambas as bordas horizontais de seu retângulo para dentro em 50 pontos.
1. Defina o retângulo e o [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) nas opções de substituição e, em seguida, substitua o texto do fragmento por duas cópias dele mesmo.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftWithoutChangingFontSize(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto rectangle = fragment->get_Rectangle();
    rectangle->set_LLX(rectangle->get_LLX() + 50);
    rectangle->set_URX(rectangle->get_URX() - 50);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Usar um retângulo de substituição baseado na página

Obtenha o primeiro fragmento da página 1 e defina um retângulo de substituição com base na MediaBox da página, com recuos de 20 pontos à esquerda, à direita e no topo. Duplique o texto do fragmento e use AdjustSpaceWidth.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione o primeiro fragmento de texto na página 1.
1. Crie um retângulo a partir da [MediaBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) da página, com recuos de 20 pontos à esquerda, à direita e no topo.
1. Defina o retângulo e [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) nas opções de substituição. Em seguida, duplique o texto do fragmento.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto mediaBox = document->get_Pages()->idx_get(1)->get_MediaBox();
    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(
        mediaBox->get_LLX() + 20, mediaBox->get_LLY(),
        mediaBox->get_URX() - 20, mediaBox->get_URY() - 20);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Redimensionar o texto de substituição para preencher um retângulo

Obtenha o primeiro fragmento da página 1, defina o retângulo de substituição como (100, 300, 512, 692) e duplique o texto. Use ScaleToFill com AdjustSpaceWidth.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione o primeiro fragmento de texto na página 1.
1. Defina os limites de substituição como (100, 300, 512, 692) e selecione [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) e `ScaleToFill`.
1. Substitua o texto do fragmento por duas cópias dele mesmo.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Reduza o texto de substituição para caber

Pegue o primeiro fragmento na página 1 e mantenha seu retângulo original como os limites de substituição. Duplicue seu texto e combine ShrinkToFit com AdjustSpaceWidth. Cada exemplo de primeiro fragmento gera uma exceção se a página não tiver fragmentos de texto.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione o primeiro fragmento de texto na página 1.
1. Use o retângulo original do fragmento como os limites de substituição e selecione [ShrinkToFit](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) e `AdjustSpaceWidth`.
1. Substitua o texto do fragmento por duas cópias dele mesmo.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Substituir um espaço reservado e defina seu estilo

Pesquisar todas as páginas pelo marcador de posição literal [Long_placeholder_Long_placeholder] e substituí-lo por John Smith, South Development Studio. Definir Calibri, tamanho 12 pontos, e texto azul-marinho. A implementação fornecida não configura explicitamente a reflow de parágrafos ou ajuste de substituição.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e pesquisar todas as páginas pelo marcador de posição literal `[Long_placeholder_Long_placeholder]`.
1. Substitua cada ocorrência por John Smith, South Development Studio.
1. Defina o texto de substituição para Calibri, 12 pontos, em azul-marinho.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AutomaticallyRearrangePageContents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"[Long_placeholder_Long_placeholder]"));
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->set_Text(String(u"John Smith, South Development Studio"));
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Calibri")));
        textFragment->get_TextState()->set_FontSize(12);
        textFragment->get_TextState()->set_ForegroundColor(Color::get_Navy());
    }

    document->Save(outputFile);
}
```

### Substituir correspondências de uma expressão regular  ZXERAB0054XZ na página 1, encontre valores correspondentes a quatro dígitos, um hífen e quatro dígitos. Substitua-os por ABC1-2XZY e aplique a fonte Verdana, cor de primeiro plano azul e fundo verde-claro

Na página 1, encontre valores com quatro dígitos, um hífen e mais quatro dígitos. Substitua-os por ABC1-2XZY e aplique a fonte Verdana, a cor azul no texto e um fundo verde-claro.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e habilite a pesquisa por expressões regulares para quatro dígitos, um hífen e mais quatro dígitos.
1. Vá para a página 1 e substitua cada ocorrência por `ABC1-2XZY`.
1. Aplique a fonte Verdana, uma cor de primeiro plano azul e um fundo verde claro em cada substituição.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextBasedOnRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d{4}-\\d{4}")));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    document->get_Pages()->idx_get(1)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->set_Text(String(u"ABC1-2XZY"));
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        fragment->get_TextState()->set_FontSize(12);
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_BackgroundColor(Color::get_LightGreen());
    }

    document->Save(outputFile);
}
```

## Substituir as fontes e remova as fontes não utilizadas

### Substituir uma fonte específica

Pesquisar todas as páginas e alterar apenas fragmentos cujo nome da fonte seja igual a Arial-BoldMT para Verdana.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e coletar fragmentos de texto de todas as páginas.
1. Verifique o nome da fonte de cada fragmento e atribuir Verdana aos fragmentos que utilizam `Arial-BoldMT`.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        if (String(u"Arial-BoldMT") == fragment->get_TextState()->get_Font()->get_FontName())
        {
            fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        }
    }

    document->Save(outputFile);
}
```

### Substituir fontes e remover recursos não utilizados

Crie TextEditOptions com RemoveUnusedFonts, navegue por todas as páginas e altere a fonte de cada fragmento encontrado para Times New Roman. Este exemplo também substitui fontes; não se trata apenas de uma operação de limpeza de recursos.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e crie um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) com [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) definido para remover as fontes não utilizadas.
1. Navegue por todas as páginas e defina a fonte de cada fragmento coletado para Times New Roman.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextEditOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveUnusedFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<TextEditOptions>(TextEditOptions::FontReplace::RemoveUnusedFonts);
    auto absorber = MakeObject<TextFragmentAbsorber>(options);
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    }

    document->Save(outputFile);
}
```

## Remover texto

### Remover texto do documento  ZXERAB0072XZ Chame RemoveAllText com o documento para remover o conteúdo de texto em todas as páginas e, em seguida, salve o resultado

Chame RemoveAllText com o documento para remover o texto de todas as páginas. Em seguida, salve o resultado.

1. Abra a entrada PDF como uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Passe o documento para [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/) para remover texto de todas as páginas.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document);
    document->Save(outputFile);
}
```

### Remover texto de uma página

Chame RemoveAllText apenas para a página 1. As demais páginas não são passadas ao método de remoção.

1. Abra a entrada PDF como uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e recupere a página 1.
1. Passe essa página para [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```

### Remover texto de uma região de página

Remova texto do retângulo (10, 200, 120, 600) na página 1. O exemplo não remove todo o conteúdo da página nem processa outras páginas.

1. Abra a entrada PDF como uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e recupere a página 1.
1. Passe a página 1 e o retângulo (10, 200, 120, 600) para [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1),
                            MakeObject<Aspose::Pdf::Rectangle>(10, 200, 120, 600, true));
    document->Save(outputFile);
}
```

### Remover fragmentos de texto invisíveis

Visitar todas as páginas com o ajuste de substituição definido como Nenhum. Definir um fragmento de texto como String::Empty apenas quando sua bandeira TextState::Invisible for verdadeira. Isso não aborda todas as formas possíveis de conteúdo oculto.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e configurar um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) com ajuste de substituição definido como `None`.
1. Visite cada página e inspecionar a bandeira [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) de cada fragmento.
1. Defina o texto dos fragmentos marcados como invisíveis como `String::Empty`.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveHiddenText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextFragmentAbsorber>();
    textAbsorber->set_TextReplaceOptions(
        MakeObject<TextReplaceOptions>(TextReplaceOptions::ReplaceAdjustment::None));
    document->get_Pages()->Accept(textAbsorber);

    for (auto &fragment : textAbsorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_Invisible())
        {
            fragment->set_Text(String::Empty);
        }
    }

    document->Save(outputFile);
}
```

## Tópicos relacionados de texto

- [Trabalhando com texto](/pdf/pt/cpp/working-with-text/)
- [Adicionar texto ao PDF em C++](/pdf/pt/cpp/add-text-to-pdf-file/)
- [Adicionar dicas de ferramentas ao texto do PDF em C++](/pdf/pt/cpp/pdf-tooltip/)
- [Usar FloatingBox para Layout de PDF em C++](/pdf/pt/cpp/floating-box/)
- [Rotacionar Texto de PDF em C++](/pdf/pt/cpp/rotate-text-inside-pdf/)
- [Pesquisar e Extrair Texto de PDF em C++](/pdf/pt/cpp/search-and-get-text-from-pdf/)
- [Formatar Texto de PDF em C++](/pdf/pt/cpp/text-formatting-inside-pdf/)

Para tipos e membros adicionais, consulte o [Aspose.PDF para referência da API C++](https://reference.aspose.com/pdf/cpp/).
