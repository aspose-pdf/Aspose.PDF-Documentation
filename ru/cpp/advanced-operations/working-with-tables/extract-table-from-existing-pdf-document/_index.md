---
title: "Извлечение таблиц из PDF на C++"
linktitle: "Извлечение таблиц"
type: docs
weight: 20
url: /ru/cpp/extract-table-from-existing-pdf-document/
description: "Чтение строк, ячеек и текстовых сегментов таблицы из существующего PDF на C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Чтение содержимого таблицы PDF с помощью TableAbsorber на C++"
Abstract: "Сканирование каждой страницы PDF на наличие таблиц с помощью TableAbsorber. Чтение текстовых сегментов каждой обнаруженной ячейки и вывод строк в консоль."
---

## Извлечение таблиц со всех страниц

Сканирование каждой страницы существующего PDF позволяет получить текст обнаруженных таблиц, который код выводит в консоль по одной строке за раз.

1. Откройте входной PDF как [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и переберите его страницы.
2. Создайте свежий [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) для каждой страницы и вызовите [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/).
3. Пройдитесь по строкам [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) и объектам [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/). Выведите текстовые сегменты каждой ячейки и завершайте каждую строку символом новой строки.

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

## Связанные темы таблиц

- [Работа с таблицами](/pdf/ru/cpp/working-with-tables/)
- [Добавление таблиц](/pdf/ru/cpp/add-table-in-existing-pdf-document/)
- [Интеграция таблиц с источниками данных](/pdf/ru/cpp/integrate-table/)
- [Обработка таблиц](/pdf/ru/cpp/manipulate-tables-in-existing-pdf/)
- [Удаление таблиц](/pdf/ru/cpp/remove-tables-from-existing-pdf/)
