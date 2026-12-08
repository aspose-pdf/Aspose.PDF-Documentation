---
title: "Удаление таблиц из существующих PDF-документов на C++"
linktitle: "Удаление таблиц"
type: docs
weight: 50
url: /ru/cpp/remove-tables-from-existing-pdf/
description: "Удаление первой обнаруженной таблицы или всех обнаруженных таблиц с выбранной PDF-страницы на C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удаление обнаруженных PDF таблиц с помощью TableAbsorber на C++"
Abstract: "Найдите таблицы на выбранной PDF-странице и удалите одну или все обнаруженные таблицы. Оба примера обрабатывают первую страницу."
---

## Удаление первой таблицы с страницы

После обнаружения таблиц на странице 1, код удаляет первую и сохраняет измененный PDF.

1. Откройте ввод PDF как [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и выберите страницу 1.
2. Вызовите [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) для поиска таблиц на этой странице.
3. Вызовите [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) с первой обнаруженной таблицей и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## Удаление всех обнаруженных таблиц со страницы

Чтобы очистить страницу 1 от обнаруженных таблиц, код удаляет каждую из них и сохраняет обновленный PDF.

1. Откройте ввод PDF как [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и выберите страницу 1.
2. Вызовите [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) для поиска таблиц на этой странице.
3. Скопируйте обнаруженные объекты [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) в вектор перед их удалением.
4. Вызовите [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) для каждого скопированной таблицы и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## См. также темы таблиц

- [Работа с таблицами](/pdf/ru/cpp/working-with-tables/)
- [Добавление таблиц](/pdf/ru/cpp/add-table-in-existing-pdf-document/)
- [Извлечение таблиц](/pdf/ru/cpp/extract-table-from-existing-pdf-document/)
- [Интеграция таблиц с источниками данных](/pdf/ru/cpp/integrate-table/)
- [Обработка таблиц](/pdf/ru/cpp/manipulate-tables-in-existing-pdf/)
