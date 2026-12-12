---
title: Criar Tabelas PDF a partir de CSV em C++
linktitle: Integração de Tabelas com Fontes de Dados
type: docs
weight: 30
url: /pt/cpp/integrate-table/
description: Ler colunas selecionadas do CSV e gravar uma tabela em um PDF em C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importar Dados CSV em uma Tabela PDF em C++
Abstract: Ler registros separados por vírgula e mapear seus cabeçalhos para colunas selecionadas da tabela. Gravar o cabeçalho e até 20 linhas de dados em um novo PDF.
---

## Criar uma tabela PDF a partir de dados CSV

A importação de CSV mapeia quatro campos (cidade, país, população e ISO3) para uma tabela PDF com cabeçalho sombreado e até 20 linhas de dados.

1. Leia as linhas do CSV em linhas e localize os quatro nomes de cabeçalho obrigatórios.
2. Crie um [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) com borda externa e borda inferior em cada célula.
3. Copie o cabeçalho e até 20 linhas de dados na ordem de coluna selecionada. Utilize cadeias vazias para valores ausentes e sombreie as células do cabeçalho.
4. Adicione a tabela a uma página em um novo [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e salve o PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## Tópicos relacionados à tabela

- [Trabalhando com Tabelas](/pdf/pt/cpp/working-with-tables/)
- [Adicionando Tabelas](/pdf/pt/cpp/add-table-in-existing-pdf-document/)
- [Extraindo Tabelas](/pdf/pt/cpp/extract-table-from-existing-pdf-document/)
- [Manipulando Tabelas](/pdf/pt/cpp/manipulate-tables-in-existing-pdf/)
- [Removendo Tabelas](/pdf/pt/cpp/remove-tables-from-existing-pdf/)
