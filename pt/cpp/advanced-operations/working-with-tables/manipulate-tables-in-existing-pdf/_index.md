---
title: Atualizar Tabelas em Documentos PDF Existentes em C++
linktitle: Manipulação de Tabelas
type: docs
weight: 40
url: /pt/cpp/manipulate-tables-in-existing-pdf/
description: Alterar o texto da célula ou substituir uma tabela detectada na primeira página de um PDF em C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Editar o Texto da Tabela PDF e Substituir Tabelas em C++
Abstract: Utilizar TableAbsorber para identificar tabelas em uma página PDF. Atualizar um fragmento de célula ou substituir a tabela detectada por uma tabela recém-criada.
---

## Substituir texto em uma célula de tabela

Para atualizar uma única célula, o código altera o segundo fragmento de texto na célula superior esquerda da primeira tabela detectada na página 1 e salva o PDF.

1. Abra o PDF de entrada como um [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione a página 1.
2. Chame [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para encontrar as tabelas nessa página.
3. Selecione a primeira tabela, sua primeira linha e sua primeira [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/)..
4. Defina o texto do segundo [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) como `New Value`. O exemplo exige pelo menos dois fragmentos de texto nessa célula.
5. Salve o [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) no PDF de saída.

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
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## Substituir uma tabela existente

Uma nova tabela de duas linhas e três colunas substitui a primeira tabela detectada na página 1.

1. Abra o PDF de entrada como um [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione a página 1.
2. Chame [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para localizar as tabelas nessa página.
3. Crie um novo [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) com duas linhas, três colunas e bordas padrão de célula.
4. Chame [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) para substituir a primeira tabela detectada e, em seguida, salve o PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## Tópicos relacionados à tabela

- [Trabalhando com Tabelas](/pdf/pt/cpp/working-with-tables/)
- [Adicionando Tabelas](/pdf/pt/cpp/add-table-in-existing-pdf-document/)
- [Extraindo Tabelas](/pdf/pt/cpp/extract-table-from-existing-pdf-document/)
- [Integrando Tabelas com Fontes de Dados](/pdf/pt/cpp/integrate-table/)
- [Removendo Tabelas](/pdf/pt/cpp/remove-tables-from-existing-pdf/)
