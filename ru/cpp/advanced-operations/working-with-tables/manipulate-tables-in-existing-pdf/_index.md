---
title: "Обновление таблиц в существующих PDF-документах на C++"
linktitle: "Обработка таблиц"
type: docs
weight: 40
url: /ru/cpp/manipulate-tables-in-existing-pdf/
description: "Изменение текста ячейки или замена обнаруженной таблицы на первой странице PDF на C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Редактировать PDF Текст таблицы и заменить таблицы в C++"
Abstract: "Использовать TableAbsorber для определения таблиц на PDF-странице. Обновить фрагмент ячейки или заменить обнаруженную таблицу новой, построенной таблицей."
---

## Замена текста в ячейке таблицы

Для обновления одной ячейки код изменяет второй текстовый фрагмент в верхней левой ячейке первой обнаруженной таблицы на странице 1 и сохраняет PDF.

1. Откройте входной PDF как [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и выбрать страницу 1.
2. Вызовите [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) для поиска таблиц на этой странице.
3. Выберите первую таблицу, первую строку и первую [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/).
4. Установите текст второго [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) в `New Value`. Образец требует как минимум два текстовых фрагмента в этой ячейке.
5. Сохраните [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) в выходной PDF.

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

## Замена существующей таблицы

Новая двухстрочная, трехстолбцовная таблица заменяет первую обнаруженную таблицу на странице 1.

1. Откройте входной PDF как [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и выбрать страницу 1.
2. Вызовите [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) для поиска таблиц на этой странице.
3. Создайте новую [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с двумя строками, тремя столбцами и стандартными границами ячеек.
4. Вызовите [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) для замены первой обнаруженной таблицы, затем сохраните PDF.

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

## Связанные темы таблиц

- [Работа с таблицами](/pdf/ru/cpp/working-with-tables/)
- [Добавление таблиц](/pdf/ru/cpp/add-table-in-existing-pdf-document/)
- [Извлечение таблиц](/pdf/ru/cpp/extract-table-from-existing-pdf-document/)
- [Интеграция таблиц с источниками данных](/pdf/ru/cpp/integrate-table/)
- [Удаление таблиц](/pdf/ru/cpp/remove-tables-from-existing-pdf/)
