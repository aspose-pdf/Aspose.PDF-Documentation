---
title: Trabalhar com tabelas em PDFs marcados em C++
linktitle: Trabalhando com Tabelas em PDFs Marcados
type: docs
weight: 40
url: /pt/cpp/working-with-table-in-tagged-pdfs/
description: Criar e estilizar tabelas PDF marcadas em C++, incluindo cabeçalhos, linhas de corpo, rodapés, células mescladas, resumos e posicionamento.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar e Estilizar Estruturas de Tabelas PDF Acessíveis em C++
Abstract: Aprenda a construir tabelas PDF marcadas com elementos de cabeçalho, corpo e rodapé utilizando Aspose.PDF for C++. Configure resumos, células mescladas, estilos de tabela e de célula, além de posicionamento.
---

Criar tabelas marcadas com elementos explícitos de cabeçalho, corpo e rodapé usando Aspose.PDF for C++. Os exemplos mostram como descrever uma tabela, mesclar células, estilizar tabelas e linhas e ajustar sua posição.

## Criar uma tabela com tags

Crie uma tabela com cabeçalho, corpo, rodapé, células mescladas e metadados de resumo.

O exemplo cria 50 linhas de corpo e utiliza Arial para o texto das células. Certifique-se de que a fonte esteja disponível.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e obtenha seu [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) com [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Defina o título e o idioma do documento com [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Crie uma tabela com [CreateTableElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e anexe-a à raiz.
1. Configure a borda e crie o cabeçalho, o corpo e o rodapé da tabela.
1. Crie uma linha de cabeçalho com células TH.
1. Crie linhas de corpo com células TD e configure texto, bordas, preenchimento e alinhamento.
1. Defina os intervalos de linha e coluna para a célula mesclada e pule as posições que ela cobre.
1. Crie a linha do rodapé.
1. Defina o resumo da tabela com uma [StructureAttribute](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureattribute/).
1. Salve o documento com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/AttributeName.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSTableElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureAttribute.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureAttributeCollection.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureAttributes.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreateTable(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example table");
    taggedContent->SetLanguage(u"en-US");

    auto tableElement = taggedContent->CreateTableElement();
    taggedContent->get_RootElement()->AppendChild(tableElement, true);
    tableElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.2f, Color::get_DarkBlue()));


    auto tableTHeadElement = tableElement->CreateTHead();
    auto tableTBodyElement = tableElement->CreateTBody();
    auto tableTFootElement = tableElement->CreateTFoot();

    auto headTrElement = tableTHeadElement->CreateTR();
    headTrElement->set_AlternativeText(u"Head Row");
    headTrElement->set_BackgroundColor(Color::get_LightGray());

    for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
        auto thElement = headTrElement->CreateTH();
        thElement->SetText(String::Format(u"Head {0}", columnIndex));
        thElement->set_BackgroundColor(Color::get_GreenYellow());
        thElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
        thElement->set_IsNoBorder(true);
        thElement->set_Margin(MakeObject<MarginInfo>(16.0, 2.0, 8.0, 2.0));
        thElement->set_Alignment(HorizontalAlignment::Right);
    }

    for (int rowIndex = 0; rowIndex < 50; rowIndex++) {
        auto trElement = tableTBodyElement->CreateTR();
        trElement->set_AlternativeText(u"Row " + rowIndex);

        for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
            int colSpan = 1;
            int rowSpan = 1;

            if (true && columnIndex == 1 && rowIndex == 1) {
                colSpan = 2;
                rowSpan = 2;
            } else if (true && ((rowIndex == 1 && columnIndex == 2)
            || (rowIndex == 2 && (columnIndex == 1 || columnIndex == 2)))) {
                continue;
            }

            auto tdElement = trElement->CreateTD();
            tdElement->SetText(String::Format(u"Cell [{0}, {1}]", rowIndex, columnIndex));
            tdElement->set_BackgroundColor(Color::get_Yellow());
            tdElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
            tdElement->set_IsNoBorder(false);
            tdElement->set_Margin(MakeObject<MarginInfo>(8.0, 2.0, 8.0, 2.0));
            tdElement->set_Alignment(HorizontalAlignment::Center);

            auto cellTextState = MakeObject<TextState>();
            cellTextState->set_ForegroundColor(Color::get_DarkBlue());
            cellTextState->set_FontSize(7.5f);
            cellTextState->set_FontStyle(FontStyles::Bold);
            cellTextState->set_Font(FontRepository::FindFont(u"Arial"));
            tdElement->set_DefaultCellTextState(cellTextState);

            tdElement->set_IsWordWrapped(true);
            tdElement->set_VerticalAlignment(VerticalAlignment::Center);
            tdElement->set_ColSpan(colSpan);
            tdElement->set_RowSpan(rowSpan);
        }
    }

    auto footTrElement = tableTFootElement->CreateTR();
    footTrElement->set_AlternativeText(u"Foot Row");
    footTrElement->set_BackgroundColor(Color::get_LightSeaGreen());

    for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
        auto tdElement = footTrElement->CreateTD();
        tdElement->SetText(String::Format(u"Foot {0}", columnIndex));
        tdElement->set_Alignment(HorizontalAlignment::Center);
        tdElement->get_StructureTextState()->set_FontSize(7.0f);
        tdElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold);
    }


    auto tableAttributes = tableElement->get_Attributes()->GetAttributes(AttributeOwnerStandard::Table());
    auto summaryAttribute = MakeObject<StructureAttribute>(AttributeKey::Summary);
    summaryAttribute->SetStringValue(u"The summary text for table");
    tableAttributes->SetAttribute(summaryAttribute);

    document->Save(outputFile);
}
```

## Estilizar uma tabela com etiquetas

Configure o layout da tabela, bordas, padrões de célula e linhas e colunas repetidas.

A ramo de células mescladas está desabilitado neste exemplo. Para intervalos ativos de linhas e colunas, consulte o exemplo de estilização de células.

1. Crie uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e obtenha sua [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) com [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Defina o título e o idioma do documento com [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Crie uma tabela com [CreateTableElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e anexe-a à raiz.
1. Defina o plano de fundo, a borda, o alinhamento, as larguras das colunas e o ajuste das colunas.
1. Configure bordas, preenchimento e formatação de texto padrão das células.
1. Defina a posição da tabela e as configurações de linha e coluna repetidas.
1. Crie linhas de cabeçalho, corpo e rodapé.
1. Aplique estilos por célula e preencha as células com texto.
1. Salve o documento com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSTableElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void StyleTable(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example table style");
    taggedContent->SetLanguage(u"en-US");

    auto tableElement = taggedContent->CreateTableElement();
    taggedContent->get_RootElement()->AppendChild(tableElement, true);

    tableElement->set_BackgroundColor(Color::get_Beige());
    tableElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.80f, Color::get_Gray()));
    tableElement->set_Alignment(HorizontalAlignment::Center);
    tableElement->set_Broken(TableBroken::Vertical);
    tableElement->set_ColumnAdjustment(ColumnAdjustment::AutoFitToWindow);
    tableElement->set_ColumnWidths(u"80 80 80 80 80");
    tableElement->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.50f, Color::get_DarkBlue()));
    tableElement->set_DefaultCellPadding(MakeObject<MarginInfo>(16.0, 2.0, 8.0, 2.0));
    tableElement->get_DefaultCellTextState()->set_ForegroundColor(Color::get_DarkCyan());
    tableElement->get_DefaultCellTextState()->set_FontSize(8.0f);
    tableElement->set_DefaultColumnWidth(u"70");
    tableElement->set_IsBordersIncluded(true);
    tableElement->set_Left(0.0f);
    tableElement->set_Top(40.0f);
    tableElement->set_RepeatingColumnsCount(2);
    tableElement->set_RepeatingRowsCount(3);

    auto rowStyle = MakeObject<TextState>();
    rowStyle->set_BackgroundColor(Color::get_LightCoral());
    tableElement->set_RepeatingRowsStyle(rowStyle);


    auto tableTHeadElement = tableElement->CreateTHead();
    auto tableTBodyElement = tableElement->CreateTBody();
    auto tableTFootElement = tableElement->CreateTFoot();

    auto headTrElement = tableTHeadElement->CreateTR();
    headTrElement->set_AlternativeText(u"Head Row");
    headTrElement->set_BackgroundColor(Color::get_LightGray());

    for (int columnIndex = 0; columnIndex < 5; columnIndex++) {
        auto thElement = headTrElement->CreateTH();
        thElement->SetText(String::Format(u"Head {0}", columnIndex));
        thElement->set_BackgroundColor(Color::get_GreenYellow());
        thElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
        thElement->set_IsNoBorder(true);
        thElement->set_Margin(MakeObject<MarginInfo>(16.0, 2.0, 8.0, 2.0));
        thElement->set_Alignment(HorizontalAlignment::Right);
    }

    for (int rowIndex = 0; rowIndex < 10; rowIndex++) {
        auto trElement = tableTBodyElement->CreateTR();
        trElement->set_AlternativeText(u"Row " + rowIndex);

        for (int columnIndex = 0; columnIndex < 5; columnIndex++) {
            int colSpan = 1;
            int rowSpan = 1;

            if (false && columnIndex == 1 && rowIndex == 1) {
                colSpan = 2;
                rowSpan = 2;
            } else if (false && ((rowIndex == 1 && columnIndex == 2)
            || (rowIndex == 2 && (columnIndex == 1 || columnIndex == 2)))) {
                continue;
            }

            auto tdElement = trElement->CreateTD();
            tdElement->SetText(String::Format(u"Cell [{0}, {1}]", rowIndex, columnIndex));
            tdElement->set_BackgroundColor(Color::get_Yellow());
            tdElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
            tdElement->set_IsNoBorder(false);
            tdElement->set_Margin(MakeObject<MarginInfo>(8.0, 2.0, 8.0, 2.0));
            tdElement->set_Alignment(HorizontalAlignment::Center);

            auto cellTextState = MakeObject<TextState>();
            cellTextState->set_ForegroundColor(Color::get_DarkBlue());
            cellTextState->set_FontSize(7.5f);
            cellTextState->set_FontStyle(FontStyles::Bold);
            cellTextState->set_Font(FontRepository::FindFont(u"Arial"));
            tdElement->set_DefaultCellTextState(cellTextState);

            tdElement->set_IsWordWrapped(true);
            tdElement->set_VerticalAlignment(VerticalAlignment::Center);
            tdElement->set_ColSpan(colSpan);
            tdElement->set_RowSpan(rowSpan);
        }
    }

    auto footTrElement = tableTFootElement->CreateTR();
    footTrElement->set_AlternativeText(u"Foot Row");
    footTrElement->set_BackgroundColor(Color::get_LightSeaGreen());

    for (int columnIndex = 0; columnIndex < 5; columnIndex++) {
        auto tdElement = footTrElement->CreateTD();
        tdElement->SetText(String::Format(u"Foot {0}", columnIndex));
        tdElement->set_Alignment(HorizontalAlignment::Center);
        tdElement->get_StructureTextState()->set_FontSize(7.0f);
        tdElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold);
    }

    document->Save(outputFile);
}
```

## Estilizar linhas de tabela

Aplique as configurações de altura de linha, paginação, bordas, preenchimento e texto padrão das células.

1. Crie uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e obtenha sua [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) com [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Defina o título e o idioma do documento com [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Crie uma tabela com [CreateTableElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e anexe-a à raiz.
1. Crie o cabeçalho, corpo e rodapé da tabela.
1. Preencha a linha de cabeçalho.
1. Crie sete linhas de corpo e defina seu fundo, bordas, altura mínima e altura fixa.
1. Configure quebras de página por linha, divisão de linhas, formatação padrão de células, preenchimento e alinhamento vertical.
1. Preencha as células do corpo e do rodapé.
1. Salve o documento com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSTableElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void StyleTableRow(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example table style");
    taggedContent->SetLanguage(u"en-US");

    auto tableElement = taggedContent->CreateTableElement();
    taggedContent->get_RootElement()->AppendChild(tableElement, true);
    auto tableTHeadElement = tableElement->CreateTHead();
    auto tableTBodyElement = tableElement->CreateTBody();
    auto tableTFootElement = tableElement->CreateTFoot();

    auto headTrElement = tableTHeadElement->CreateTR();
    headTrElement->set_AlternativeText(u"Head Row");
    for (int colIndex = 0; colIndex < 3; colIndex++) {
        headTrElement->CreateTH()->SetText(String::Format(u"Head {0}", colIndex));
    }

    for (int rowIndex = 0; rowIndex < 7; rowIndex++) {
        auto trElement = tableTBodyElement->CreateTR();
        trElement->set_AlternativeText(u"Row " + rowIndex);
        trElement->set_BackgroundColor(Color::get_LightGoldenrodYellow());
        trElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.75f, Color::get_DarkGray()));
        trElement->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.50f, Color::get_Blue()));
        trElement->set_MinRowHeight(100.0);
        trElement->set_FixedRowHeight(120.0);
        trElement->set_IsInNewPage(rowIndex % 3 == 1);
        trElement->set_IsRowBroken(true);

        auto cellTextState = MakeObject<TextState>();
        cellTextState->set_ForegroundColor(Color::get_Red());
        trElement->set_DefaultCellTextState(cellTextState);
        trElement->set_DefaultCellPadding(MakeObject<MarginInfo>(16.0, 2.0, 8.0, 2.0));
        trElement->set_VerticalAlignment(VerticalAlignment::Bottom);

        for (int colIndex = 0; colIndex < 3; colIndex++) {
            trElement->CreateTD()->SetText(String::Format(u"Cell [{0}, {1}]", rowIndex, colIndex));
        }
    }

    auto footTrElement = tableTFootElement->CreateTR();
    footTrElement->set_AlternativeText(u"Foot Row");
    for (int colIndex = 0; colIndex < 3; colIndex++) {
        footTrElement->CreateTD()->SetText(String::Format(u"Foot {0}", colIndex));
    }

    document->Save(outputFile);
}
```

## Estilo de células e intervalos de tabela

Defina a aparência da célula e una uma célula em duas linhas e duas colunas.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e obtenha seu [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) com [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Defina o título e o idioma do documento com [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Crie uma tabela com [CreateTableElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e anexe-a à raiz.
1. Crie o cabeçalho, corpo e rodapé da tabela.
1. Crie células de cabeçalho e defina sua formatação.
1. Crie células de corpo e definir texto, fundo, borda, margens, alinhamento e estado do texto.
1. Configure a quebra de linha e o alinhamento vertical.
1. Defina ColSpan e RowSpan para a célula mesclada, pulando as posições das células cobertas.
1. Preencha e estilize o rodapé.
1. Salve o documento com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSTableElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void StyleTableCell(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example table cell style");
    taggedContent->SetLanguage(u"en-US");

    auto tableElement = taggedContent->CreateTableElement();
    taggedContent->get_RootElement()->AppendChild(tableElement, true);

    auto tableTHeadElement = tableElement->CreateTHead();
    auto tableTBodyElement = tableElement->CreateTBody();
    auto tableTFootElement = tableElement->CreateTFoot();

    auto headTrElement = tableTHeadElement->CreateTR();
    headTrElement->set_AlternativeText(u"Head Row");
    headTrElement->set_BackgroundColor(Color::get_LightGray());

    for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
        auto thElement = headTrElement->CreateTH();
        thElement->SetText(String::Format(u"Head {0}", columnIndex));
        thElement->set_BackgroundColor(Color::get_GreenYellow());
        thElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
        thElement->set_IsNoBorder(true);
        thElement->set_Margin(MakeObject<MarginInfo>(16.0, 2.0, 8.0, 2.0));
        thElement->set_Alignment(HorizontalAlignment::Right);
    }

    for (int rowIndex = 0; rowIndex < 4; rowIndex++) {
        auto trElement = tableTBodyElement->CreateTR();
        trElement->set_AlternativeText(u"Row " + rowIndex);

        for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
            int colSpan = 1;
            int rowSpan = 1;

            if (true && columnIndex == 1 && rowIndex == 1) {
                colSpan = 2;
                rowSpan = 2;
            } else if (true && ((rowIndex == 1 && columnIndex == 2)
            || (rowIndex == 2 && (columnIndex == 1 || columnIndex == 2)))) {
                continue;
            }

            auto tdElement = trElement->CreateTD();
            tdElement->SetText(String::Format(u"Cell [{0}, {1}]", rowIndex, columnIndex));
            tdElement->set_BackgroundColor(Color::get_Yellow());
            tdElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
            tdElement->set_IsNoBorder(false);
            tdElement->set_Margin(MakeObject<MarginInfo>(8.0, 2.0, 8.0, 2.0));
            tdElement->set_Alignment(HorizontalAlignment::Center);

            auto cellTextState = MakeObject<TextState>();
            cellTextState->set_ForegroundColor(Color::get_DarkBlue());
            cellTextState->set_FontSize(7.5f);
            cellTextState->set_FontStyle(FontStyles::Bold);
            cellTextState->set_Font(FontRepository::FindFont(u"Arial"));
            tdElement->set_DefaultCellTextState(cellTextState);

            tdElement->set_IsWordWrapped(true);
            tdElement->set_VerticalAlignment(VerticalAlignment::Center);
            tdElement->set_ColSpan(colSpan);
            tdElement->set_RowSpan(rowSpan);
        }
    }

    auto footTrElement = tableTFootElement->CreateTR();
    footTrElement->set_AlternativeText(u"Foot Row");
    footTrElement->set_BackgroundColor(Color::get_LightSeaGreen());

    for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
        auto tdElement = footTrElement->CreateTD();
        tdElement->SetText(String::Format(u"Foot {0}", columnIndex));
        tdElement->set_Alignment(HorizontalAlignment::Center);
        tdElement->get_StructureTextState()->set_FontSize(7.0f);
        tdElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold);
    }


    document->Save(outputFile);
}
```

## Ajustar posição da tabela

Aplicar PositionSettings a uma tabela marcada antes de adicionar suas linhas e células.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e obtenha seu [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) com [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Defina o título e o idioma do documento com [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Crie uma tabela com [CreateTableElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) e anexe-a à raiz.
1. Crie PositionSettings com uma margem esquerda e sinalizadores explícitos de alinhamento e paginação.
1. Aplique as configurações à tabela com AdjustPosition().
1. Crie linhas de cabeçalho, corpo e rodapé.
1. Preencha e estilize as células, incluindo a célula mesclada.
1. Salve o documento com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSTableElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void AdjustTablePosition(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example table position");
    taggedContent->SetLanguage(u"en-US");

    auto tableElement = taggedContent->CreateTableElement();
    taggedContent->get_RootElement()->AppendChild(tableElement, true);

    auto positionSettings = MakeObject<PositionSettings>();
    positionSettings->set_HorizontalAlignment(HorizontalAlignment::None);
    positionSettings->set_Margin(MakeObject<MarginInfo>(20, 0, 0, 0));
    positionSettings->set_VerticalAlignment(VerticalAlignment::None);
    positionSettings->set_IsFirstParagraphInColumn(false);
    positionSettings->set_IsKeptWithNext(false);
    positionSettings->set_IsInNewPage(false);
    positionSettings->set_IsInLineParagraph(false);
    tableElement->AdjustPosition(positionSettings);


    auto tableTHeadElement = tableElement->CreateTHead();
    auto tableTBodyElement = tableElement->CreateTBody();
    auto tableTFootElement = tableElement->CreateTFoot();

    auto headTrElement = tableTHeadElement->CreateTR();
    headTrElement->set_AlternativeText(u"Head Row");
    headTrElement->set_BackgroundColor(Color::get_LightGray());

    for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
        auto thElement = headTrElement->CreateTH();
        thElement->SetText(String::Format(u"Head {0}", columnIndex));
        thElement->set_BackgroundColor(Color::get_GreenYellow());
        thElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
        thElement->set_IsNoBorder(true);
        thElement->set_Margin(MakeObject<MarginInfo>(16.0, 2.0, 8.0, 2.0));
        thElement->set_Alignment(HorizontalAlignment::Right);
    }

    for (int rowIndex = 0; rowIndex < 4; rowIndex++) {
        auto trElement = tableTBodyElement->CreateTR();
        trElement->set_AlternativeText(u"Row " + rowIndex);

        for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
            int colSpan = 1;
            int rowSpan = 1;

            if (true && columnIndex == 1 && rowIndex == 1) {
                colSpan = 2;
                rowSpan = 2;
            } else if (true && ((rowIndex == 1 && columnIndex == 2)
            || (rowIndex == 2 && (columnIndex == 1 || columnIndex == 2)))) {
                continue;
            }

            auto tdElement = trElement->CreateTD();
            tdElement->SetText(String::Format(u"Cell [{0}, {1}]", rowIndex, columnIndex));
            tdElement->set_BackgroundColor(Color::get_Yellow());
            tdElement->set_Border(MakeObject<BorderInfo>(BorderSide::All, 4.0f, Color::get_Gray()));
            tdElement->set_IsNoBorder(false);
            tdElement->set_Margin(MakeObject<MarginInfo>(8.0, 2.0, 8.0, 2.0));
            tdElement->set_Alignment(HorizontalAlignment::Center);

            auto cellTextState = MakeObject<TextState>();
            cellTextState->set_ForegroundColor(Color::get_DarkBlue());
            cellTextState->set_FontSize(7.5f);
            cellTextState->set_FontStyle(FontStyles::Bold);
            cellTextState->set_Font(FontRepository::FindFont(u"Arial"));
            tdElement->set_DefaultCellTextState(cellTextState);

            tdElement->set_IsWordWrapped(true);
            tdElement->set_VerticalAlignment(VerticalAlignment::Center);
            tdElement->set_ColSpan(colSpan);
            tdElement->set_RowSpan(rowSpan);
        }
    }

    auto footTrElement = tableTFootElement->CreateTR();
    footTrElement->set_AlternativeText(u"Foot Row");
    footTrElement->set_BackgroundColor(Color::get_LightSeaGreen());

    for (int columnIndex = 0; columnIndex < 4; columnIndex++) {
        auto tdElement = footTrElement->CreateTD();
        tdElement->SetText(String::Format(u"Foot {0}", columnIndex));
        tdElement->set_Alignment(HorizontalAlignment::Center);
        tdElement->get_StructureTextState()->set_FontSize(7.0f);
        tdElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold);
    }

    document->Save(outputFile);
}
```
