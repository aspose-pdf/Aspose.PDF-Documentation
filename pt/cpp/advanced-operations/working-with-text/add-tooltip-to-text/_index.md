---
title: Adicionar Dicas de Ferramenta ao Texto PDF em C++
linktitle: Dica de Ferramenta PDF
type: docs
weight: 20
url: /pt/cpp/pdf-tooltip/
description: Adicionar dicas de ferramenta ao texto PDF pesquisado e mostrar um campo de texto oculto ao passar o mouse usando campos de formulário e ações em C++
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar dicas de ferramenta para texto PDF em C++
Abstract: Utilizar os resultados da pesquisa de texto para posicionar campos de formulário interativos sobre o texto PDF. Os exemplos definem dicas de ferramenta para botões e anexam ações de exibição e ocultamento a um campo de texto somente leitura.
---

Criar dicas de ferramenta para texto PDF com campos de formulário posicionados sobre o texto correspondente. Esses exemplos geram um PDF de uma página, salvam e o reabrem para obter os limites do texto e, em seguida, adicionam os campos interativos. O comportamento da dica de ferramenta e do evento ao passar o mouse depende do visualizador PDF dar suporte a campos de formulário e ações.

## Antes de começar

Configure um projeto C++ com Aspose.PDF for C++ e aplique sua licença, se disponível. Os trechos são funções independentes adaptadas dos exemplos fornecidos: a qualificação de cabeçalho e namespace do projeto-exemplo foram removidas, enquanto as operações de PDF foram preservadas. Inclua os cabeçalhos mostrados com cada função e chame-a a partir do seu aplicativo. Funções auxiliares, quando necessárias, são incluídas no mesmo bloco.

Passe o caminho de destino do PDF como `outputFile`. A maioria das funções cria seu próprio texto e não utiliza `inputFile`; as exceções que lêem texto, imagens ou fontes são descritas abaixo. Certifique-se de que as fontes nomeadas em cada exemplo estejam disponíveis.

As APIs principais utilizadas aqui são [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## Dicas de ferramentas de texto

### Adicionar dicas de ferramentas ao texto pesquisado

Pesquise o texto gerado em todas as páginas e crie objetos ButtonField sobre os retângulos correspondentes. Defina AlternateName como o texto curto ou longo da dica de ferramenta e adicione os campos à página 1, que é a única página criada por este exemplo.

1. Crie e salve um PDF de uma página contendo as frases a serem pesquisadas.
1. Reabra o PDF e utilize [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para localizar ambas as frases em todo o documento.
1. Crie um [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) sobre cada correspondência, defina seu `AlternateName` como o texto da dica de ferramenta e adicione os campos à página 1.
1. Salve o PDF em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### Exiba um bloco de texto oculto ao passar o mouse

Procure pela frase gerada e use sua primeira ocorrência como o retângulo de gatilho. Adicione um campo TextBoxField oculto e somente leitura na página 1, nas coordenadas (100, 700, 220, 740), em seguida, anexe objetos HideAction aos eventos OnEnter e OnExit do botão para mostrar e ocultar o campo.

1. Crie e salve um PDF de uma página contendo a frase de gatilho.
1. Reabra o PDF, procure pela frase com [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), e use a primeira ocorrência como o retângulo de gatilho.
1. Adicione um [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) oculto e somente leitura à página 1 e posicione um [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) sobre a ocorrência.
1. Anexe objetos [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) aos eventos `OnEnter` e `OnExit` do botão para mostrar e ocultar a caixa de texto.
1. Salve o PDF como `outputFile` usando [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## Tópicos relacionados de texto

- [Trabalhando com texto](/pdf/pt/cpp/working-with-text/)
- [Adicionar texto ao PDF em C++](/pdf/pt/cpp/add-text-to-pdf-file/)
- [Usar FloatingBox para layout de PDF em C++](/pdf/pt/cpp/floating-box/)
- [Substituir texto no PDF com C++](/pdf/pt/cpp/replace-text-in-pdf/)
- [Rotacionar texto no PDF em C++](/pdf/pt/cpp/rotate-text-inside-pdf/)
- [Pesquisar e Extrair Texto em PDF em C++](/pdf/pt/cpp/search-and-get-text-from-pdf/)
- [Formatar Texto em PDF em C++](/pdf/pt/cpp/text-formatting-inside-pdf/)

Para tipos e membros adicionais, consulte a [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
