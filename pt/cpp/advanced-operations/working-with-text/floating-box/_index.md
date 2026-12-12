---
title: "Utilizar FloatingBox para o Layout em PDF em C++"
linktitle: "Utilizando FloatingBox"
type: docs
weight: 30
url: /pt/cpp/floating-box/
description: "Criar contêineres FloatingBox com bordas, colunas, cores de fundo, deslocamentos e alinhamento em documentos PDF usando C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Construir contêineres de texto flutuante e layouts em colunas em C++"
Abstract: "Posicionar texto dentro de contêineres FloatingBox com Aspose.PDF for C++. Configurar bordas, larguras e espaçamento entre colunas, cores de fundo, posicionamento absoluto e alinhamento horizontal e vertical."
---

Um FloatingBox agrupa parágrafos dentro de um contêiner configurável. Utilize-o para blocos de texto com bordas, layouts em colunas, planos de fundo e conteúdo de página posicionado. Cada exemplo abaixo cria um novo documento PDF.

## Antes de começar

Configure um projeto C++ com Aspose.PDF for C++ e aplique sua licença, se disponível. Os trechos são funções independentes adaptadas dos exemplos fornecidos: a qualificação de namespace e o cabeçalho do projeto de exemplo foram removidos, enquanto as operações PDF foram preservadas. Inclua os cabeçalhos indicados em cada função e chame-a a partir da sua aplicação. Funções auxiliares, quando necessárias, são incluídas no mesmo bloco.

Passe o caminho de destino do PDF como `outputFile`. A maioria das funções cria seu próprio texto e não utiliza `inputFile`; as exceções que lêem texto, imagens ou fontes são descritas abaixo. Certifique-se de que as fontes nomeadas em cada exemplo estejam disponíveis.

As principais APIs utilizadas aqui são [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) e [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Uso básico do FloatingBox

### Criar um container de texto com borda

Criar uma FloatingBox de 400 por 30 pontos, com borda verde-escura, desabilitar repetição e adicionar um fragmento de texto antes de adicionar a caixa aos parágrafos da página.

1. Crie uma página e uma [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de 400 por 30 pontos, com borda verde-escura.
1. Desabilitar a repetição da caixa, adicionar um fragmento de texto à caixa e adicionar a caixa aos parágrafos da página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Suporte a múltiplas colunas  ZXERAB0018XZ Fluir texto em três colunas

### Distribuir texto em três colunas

Calcular as larguras das colunas a partir da largura da página, das margens e dos espaços de 10 pontos. Configurar três colunas em um FloatingBox repetitivo e adicionar dez cópias do parágrafo fornecido.

1. Crie uma página e calcular as larguras das colunas a partir da largura da página, das margens e dos espaços de 10 pontos.
1. Configure um [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) repetitivo com três colunas e as larguras e espaçamentos calculados.
1. Adicione dez cópias do parágrafo à caixa e adicionar a caixa à página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Inicie cada parágrafo em uma coluna

Utilize a mesma configuração de três colunas e defina IsFirstParagraphInColumn em cada fragmento adicionado para forçar a início de uma nova coluna.

1. Crie uma página e configure um [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) repetível com três colunas separadas por espaços de 10 pontos.
1. Habilite o [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) em cada fragmento antes de adicioná-lo à caixa.
1. Adicione a caixa aos parágrafos da página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Fundo e posicionamento

### Definir uma cor de fundo

Criar uma caixa de 400 por 30 pontos com fundo verde-claro e repetição desativada.

1. Crie uma página e um [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de 400 por 30 pontos com fundo verde-claro.
1. Desativar repetição, adicionar texto à caixa e adicionar a caixa aos parágrafos da página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Posicionar uma caixa com deslocamentos

Definir o Top (Superior) para 45 e o Left (Esquerda) para 15, escolher o posicionamento Absoluto e adicionar a caixa com borda entre dois fragmentos de texto comuns.

1. Crie uma [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) com borda e adicionar um fragmento de texto a ela.
1. Defina `Top` para 45, `Left` para 15 e o modo de posicionamento para `Absolute`.
1. Insira a caixa entre dois fragmentos de texto nos parágrafos da página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### Alinhar contêineres flutuantes

Criar três caixas com bordas de 100 por 100 pontos, alinhadas à direita. Comparar o alinhamento vertical inferior, central e superior.

1. Crie um [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e três caixas com bordas de 100 por 100 pontos com texto.
1. Alinhar à direita as caixas e definir os alinhamentos verticais como inferior, central e superior, respectivamente.
1. Adicione todas as três caixas aos parágrafos da página.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## Tópicos relacionados de texto

- [Trabalhando com texto](/pdf/pt/cpp/working-with-text/)
- [Adicionar texto ao PDF em C++](/pdf/pt/cpp/add-text-to-pdf-file/)
- [Adicionar dicas de ferramentas ao texto do PDF em C++](/pdf/pt/cpp/pdf-tooltip/)
- [Substituir texto no PDF com C++](/pdf/pt/cpp/replace-text-in-pdf/)
- [Rotacionar Texto de PDF em C++](/pdf/pt/cpp/rotate-text-inside-pdf/)
- [Pesquisar e Extrair Texto de PDF em C++](/pdf/pt/cpp/search-and-get-text-from-pdf/)
- [Formatar Texto de PDF em C++](/pdf/pt/cpp/text-formatting-inside-pdf/)

Para tipos e membros adicionais, consulte o [Aspose.PDF para referência da API C++](https://reference.aspose.com/pdf/cpp/).
