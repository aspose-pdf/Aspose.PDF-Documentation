---
title: "Создание PDF таблиц из CSV на C++"
linktitle: "Интеграция таблиц с источниками данных"
type: docs
weight: 30
url: /ru/cpp/integrate-table/
description: "Чтение выбранных столбцов CSV и запись таблицы в PDF на C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Импортируйте данные CSV в таблицу PDF на C++"
Abstract: "Считывайте записи, разделенные запятыми, и сопоставляйте их заголовки с выбранными столбцами таблицы. Записывайте заголовок и до 20 строк данных в новую PDF."
---

## Создание таблицы PDF из данных CSV

Импорт CSV отображает четыре поля (город, страна, население и ISO3) в таблицу PDF с заштрихованной заголовочной строкой и до 20 строк данных.

1. Считайте строки CSV в строки и найдите четыре необходимых названия заголовков.
2. Создайте таблицу [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с внешней и нижней границей для каждой ячейки.
3. Скопируйте заголовок и до 20 строк данных в выбранном порядке столбцов. Используйте пустые строки для пропущенных значений и заштрихуйте ячейки заголовка.
4. Добавьте таблицу на страницу в новом [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и сохраните PDF.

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

## См. также темы таблиц

- [Работа с таблицами](/pdf/ru/cpp/working-with-tables/)
- [Добавление таблиц](/pdf/ru/cpp/add-table-in-existing-pdf-document/)
- [Извлечение таблиц](/pdf/ru/cpp/extract-table-from-existing-pdf-document/)
- [Обработка таблиц](/pdf/ru/cpp/manipulate-tables-in-existing-pdf/)
- [Удаление таблиц](/pdf/ru/cpp/remove-tables-from-existing-pdf/)
