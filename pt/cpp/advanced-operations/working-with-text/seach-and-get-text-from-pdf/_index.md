---
title: Pesquisar e Extrair Texto de PDF em C++
linktitle: Pesquisar e Obter Texto
type: docs
weight: 60
url: /pt/cpp/search-and-get-text-from-pdf/
description: Pesquisar e extrair texto de PDF, inspecionar propriedades de fragmentos, usar expressões regulares e adicionar links às ocorrências em C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extrair texto de PDF e inspecionar os resultados da pesquisa em C++
Abstract: Utilizar TextAbsorber para strings extraídas e TextFragmentAbsorber para fragmentos de texto e suas propriedades. Os exemplos abrangem filtros de página e região, expressões regulares, múltiplos padrões, inspeção de estilo, hiperlinks e saída de imagem da página.
---

Use TextAbsorber quando você precisar de uma string de texto e TextFragmentAbsorber quando precisar de correspondências individuais, posições ou propriedades de fonte. Os exemplos lêm texto existente em PDF; eles não realizam OCR em imagens digitalizadas. Os índices de página nestes exemplos em C++ começam em 1.

## Antes de começar

Configure um projeto C++ com Aspose.PDF for C++ e aplique sua licença, se disponível. Os trechos são funções independentes adaptadas dos exemplos fornecidos: a inclusão do cabeçalho e a qualificação de namespace do projeto-exemplo foram removidas, enquanto as operações de PDF foram preservadas. Inclua os cabeçalhos mostrados para cada função e chame-a a partir do seu aplicativo. Funções auxiliares, quando necessárias, estão incluídas no mesmo bloco.

Passe o caminho existente da PDF como `inputFile`. Exemplos que acessam a página 2 exigem pelo menos duas páginas. Exemplos exclusivos de console não utilizam `outputFile`; o exemplo com hiperlink grava uma PDF, e o exemplo de renderização de página grava arquivos PNG.

As principais APIs utilizadas aqui são [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/), [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Extrair texto e inspecionar fragmentos

### Extrair texto de uma região em todas as páginas

Use a extração de texto puro e um retângulo de busca (0, 0, 842, 250), em seguida, visite cada página. Imprima a string extraída resultante; apesar do rótulo do console, isso não é uma contagem de fragmentos.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e crie um [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) no modo de extração [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Restringir a extração ao retângulo (0, 0, 842, 250) e visitar todas as páginas.
1. Imprima o texto extraído.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Extrair texto de uma região na página 2

Use as mesmas configurações de extração e retângulo, mas acesse apenas a página 2. O documento de entrada deve conter pelo menos duas páginas.

1. Abra um PDF contendo pelo menos duas páginas como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e crie um [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) no modo [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Restringir a extração ao retângulo (0, 0, 842, 250) e visitar a página 2.
1. Imprima o texto extraído.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Inspecionar propriedades do fragmento de texto

Visite todas as páginas e imprima cada fragmento de texto, posição, recuos X e Y, nome da fonte, acessibilidade e sinalizadores de incorporação da fonte, status de subconjunto, tamanho e cor de primeiro plano.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e visite todas as páginas com um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Leia o texto, posição, nome da fonte e sinalizações, tamanho da fonte e cor de primeiro plano de cada fragmento.
1. Imprima as propriedades coletadas.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### Encontre uma frase na página 2

Buscar na página 2 por "whale" e imprimir o texto e a posição de cada resultado.

1. Abra um PDF contendo pelo menos duas páginas como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e crie um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para `whale`.
1. Visite a página 2 e imprima o texto e a posição de cada correspondência.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Reutilizar um absorvedor entre visitas

Pesquise a página 1 por "whale" e imprima os resultados acumulados. Em seguida, visite a página 2 e todo o documento com o mesmo absorvedor antes de imprimir novamente. Visitas repetidas podem acumular correspondências repetidas; este não é um relatório página por página com deduplicação.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e defina a frase absorvedora como `whale`.
1. Visite a página 1 e imprima suas correspondências.
1. Reutilize o mesmo absorvedor para visitar a página 2 e, em seguida, o documento inteiro.
1. Imprima as correspondências acumuladas, incluindo quaisquer duplicatas.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## Frases e padrões de busca

### Encontre uma frase em uma região da página

Pesquise por elephant dentro de (0, 0, 842, 250) na página 2 e imprima cada correspondência e sua posição.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e configure um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para `elephant` dentro de (0, 0, 842, 250).
1. Visite a página 2 e imprima cada correspondência e sua posição.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Pesquisar com uma expressão regular

Pesquisar página 2 por números decimais usando o padrão \d+\.\d+ com a pesquisa de expressão regular ativada.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e configure um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) com o padrão de número decimal `\d+\.\d+` e pesquisa por expressão regular.
1. Visite a página 2 e imprima cada correspondência e sua posição.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Buscar múltiplos padrões

Pesquise em cada página usando expressões regulares separadas para baleia e elefante. Leia cada coleção de resultados de padrões de RegexResults e imprima o texto do fragmento e a posição.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e crie um absorvedor com expressões regulares separadas para `whale` e `elephant`.
1. Visite todas as páginas e recupere as correspondências de cada padrão de [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Imprima o texto e a posição de cada correspondência.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## Usar e inspecionar resultados de busca

### Transformar palavras correspondentes em hyperlinks

Na página 1, pesquise por "whale" ou "elephant", estilize cada ocorrência em azul com sublinhado e atribua um WebHyperlink da Wikipedia com base na palavra encontrada. Salve o PDF modificado.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e pesquise na página 1 por `whale` ou `elephant` usando uma expressão regular.
1. Estilize cada fragmento correspondente em azul com sublinhado.
1. Atribua um [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) ao artigo da Wikipédia correspondente à palavra encontrada.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### Inspecionar fragmentos em negrito e invisíveis

Visite a página 1 e imprima os fragmentos cujo FontStyle seja igual a Bold e os fragmentos com Invisible habilitado. A verificação de igualdade visa o valor exato Bold, e não todas as combinações contendo a flag bold.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e colete fragmentos de texto da página 1.
1. Imprima o texto dos fragmentos cujo estilo de fonte seja igual a `Bold`.
1. Verifique a flag [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) de forma independente e imprima o texto dos fragmentos marcados como invisíveis.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### Renderizar páginas e relatar coordenadas de texto

Pesquisar sequências de não-espaços em cada página, renderizar cada página como PNG a 150 DPI e imprimir as coordenadas superiores Y dos fragmentos e das páginas. Passar um outputFile terminado em .png para que o número da página possa ser inserido em cada nome de saída. A implementação fornecida não desenha anotações de realce nem salva um PDF realçado.

1. Abra o PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e configure um absorvedor de expressão regular para correspondências de sequências sem espaços em branco.
1. Visite cada página e renderize-a como um PNG numerado a 150 DPI com [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/).
1. Imprima a coordenada Y superior de cada fragmento encontrado ao lado da coordenada Y superior da página.

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## Tópicos relacionados de texto

- [Trabalhando com texto](/pdf/pt/cpp/working-with-text/)
- [Adicionar Texto ao PDF em C++](/pdf/pt/cpp/add-text-to-pdf-file/)
- [Adicionar Dicas de Ferramentas ao Texto de PDF em C++](/pdf/pt/cpp/pdf-tooltip/)
- [Utilize FloatingBox para Layout de PDF em C++](/pdf/pt/cpp/floating-box/)
- [Substituir Texto em PDF com C++](/pdf/pt/cpp/replace-text-in-pdf/)
- [Girar Texto do PDF em C++](/pdf/pt/cpp/rotate-text-inside-pdf/)
- [Format PDF Text in C++](/pdf/pt/cpp/text-formatting-inside-pdf/)

Para tipos e membros adicionais, consulte a [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
