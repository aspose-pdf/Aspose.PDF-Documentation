---
title: Extrair Tabelas do PDF em C++
linktitle: Extraindo Tabelas
type: docs
weight: 20
url: /pt/cpp/extract-table-from-existing-pdf-document/
description: Ler linhas de tabelas, células e segmentos de texto a partir de um PDF existente em C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ler Conteúdo de Tabelas PDF com TableAbsorber em C++
Abstract: Escaneie cada página PDF em busca de tabelas usando TableAbsorber. Leia os segmentos de texto de cada célula detectada e imprima as linhas no console.
---

## Extrair tabelas de todas as páginas

Escaneando cada página de um PDF existente, obtém-se o texto das tabelas detectadas, que o código imprime no console, uma linha por linha.

1. Abra o PDF de entrada como um [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e percorra suas páginas.
2. Crie um [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) novo para cada página e chame [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)..
3. Percorra as linhas do [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) e os objetos [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/). Imprima os segmentos de texto de cada célula e termine cada linha com uma quebra de linha.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## Tópicos relacionados a tabelas

- [Trabalhando com Tabelas](/pdf/pt/cpp/working-with-tables/)
- [Adicionando Tabelas](/pdf/pt/cpp/add-table-in-existing-pdf-document/)
- [Integrando Tabelas com Fontes de Dados](/pdf/pt/cpp/integrate-table/)
- [Manipulando Tabelas](/pdf/pt/cpp/manipulate-tables-in-existing-pdf/)
- [Removendo Tabelas](/pdf/pt/cpp/remove-tables-from-existing-pdf/)
