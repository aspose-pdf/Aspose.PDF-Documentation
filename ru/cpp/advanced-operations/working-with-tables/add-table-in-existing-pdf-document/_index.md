---
title: "Добавление таблиц в PDF на C++"
linktitle: "Добавление таблиц"
type: docs
weight: 10
url: /ru/cpp/add-table-in-existing-pdf-document/
description: "Создайте таблицы PDF с объединением ячеек, изображениями, границами, отступами и повторяющимися заголовками на C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создайте и оформите таблицы PDF на C++"
Abstract: "Создайте таблицы с отформатированными ячейками, изображениями и фрагментами LaTeX. Управляйте размером столбцов, разрывами страниц и повторяющимися строками или столбцами."
---

## Создание базовых таблиц

### Создание таблицы

Сгенерированный PDF содержит таблицу из трех столбцов с десятью строками примерного текста.

1. Создайте [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), добавьте страницу и создайте [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/).
2. Используйте [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) для установки светло-серых границ для таблицы и ее ячеек.
3. Добавьте 10 строк, каждая из которых содержит три текстовых ячейки, через [`Rows`](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) и [`Cells`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/).
4. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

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

using namespace System;
using namespace Aspose::Pdf;

void CreateTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 5, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 5, Color::get_LightGray()));
    for (int rowCount = 0; rowCount < 10; rowCount++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 1)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 2)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 3)"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### Добавление изображения в ячейку таблицы

Двухколо́нчатая таблица отображает путь к исходному файлу рядом с предварительным просмотром изображения размером 50 на 50 пунктов.

1. Создайте двухколоночную [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) и добавьте строку.
2. Введите путь к изображению в первую ячейку как [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
3. Загрузите файл в [`Image`](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), установите его ширину и высоту в 50 пунктов и добавьте его в абзацы второй ячейки.
4. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImage(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 100");

    auto row = table->get_Rows()->Add();
    row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(inputFile));
    auto image = MakeObject<Image>();
    image->set_File(inputFile);
    image->set_FixWidth(50);
    image->set_FixHeight(50);
    row->get_Cells()->Add()->get_Paragraphs()->Add(image);

    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);

}
```

### Добавление SVG-изображений в таблицу

Создайте каталог SVG в PDF, назначив каждому файлу свою строку с путем и предварительным просмотром.

1. Передайте путь к каталогу, содержащему три указанных SVG-файла, как входной путь.
2. Создайте двухстолбцовую [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) и добавьте строку для каждого файла.
3. Добавьте путь к файлу в первую ячейку и [`Image`](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) с типом файла `Svg` и фиксированными размерами во вторую ячейку.
4. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/io/path.h>
#include <vector>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddSvgImage(String inputFile, String outputFile)
{
    std::vector<String> imageFiles;
    for (const auto &name : {u"genetic-algorithm-svgrepo-com.svg", u"genetic-research-svgrepo-com.svg",
                             u"gene-structure-svgrepo-com.svg"})
        imageFiles.push_back(System::IO::Path::Combine(inputFile, name));

    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 100");
    for (const auto &imageFile : imageFiles)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(imageFile));
        auto image = MakeObject<Image>();
        image->set_FileType(ImageFileType::Svg);
        image->set_File(imageFile);
        image->set_FixWidth(50);
        image->set_FixHeight(50);
        row->get_Cells()->Add()->get_Paragraphs()->Add(image);
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### Объединение строк и столбцов

Одна ячейка занимает два столбца, а другая — два ряда, демонстрируя оба способа объединения ячеек.

1. Создайте [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с пятью строками и раскладкой в четыре столбца.
2. Используйте [`Cell::set_ColSpan()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/set_colspan/) для объединения двух столбцов во второй строке.
3. Используйте [`Cell::set_RowSpan()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/set_rowspan/) для объединения четвертой и пятой строк и при заполнении пятой строки пропустите занятый столбец.
4. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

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

using namespace System;
using namespace Aspose::Pdf;

void AddRowspanOrColspan(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));

    auto row1 = table->get_Rows()->Add();
    for (int cellCount = 1; cellCount < 5; cellCount++)
    {
        row1->get_Cells()->Add(String(u"Test 1") + String::Format(u"{0}", cellCount));
    }

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"Test 2 1");
    auto cell = row2->get_Cells()->Add(u"Test 2 2");
    cell->set_ColSpan(2);
    row2->get_Cells()->Add(u"Test 2 4");

    auto row3 = table->get_Rows()->Add();
    row3->get_Cells()->Add(u"Test 3 1");
    row3->get_Cells()->Add(u"Test 3 2");
    row3->get_Cells()->Add(u"Test 3 3");
    row3->get_Cells()->Add(u"Test 3 4");

    auto row4 = table->get_Rows()->Add();
    row4->get_Cells()->Add(u"Test 4 1");
    cell = row4->get_Cells()->Add(u"Test 4 2");
    cell->set_RowSpan(2);
    row4->get_Cells()->Add(u"Test 4 3");
    row4->get_Cells()->Add(u"Test 4 4");

    auto row5 = table->get_Rows()->Add();
    row5->get_Cells()->Add(u"Test 5 1");
    row5->get_Cells()->Add(u"Test 5 3");
    row5->get_Cells()->Add(u"Test 5 4");

    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### Применение границ к таблицам и ячейкам

Толстая внешняя граница обрамляет сетку ячеек, и одна ячейка отображает свой текст с отключенным переносом строк.

1. Создайте трехколоночную [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) и добавьте ее на страницу.
2. Используйте [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) для установки внешней границы толщиной 1 пункта и стандартной границы ячейки толщиной 0,1 пункта.
3. Установите стандартное внутреннее отступы ячеек с помощью [`MarginInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), заполните две строки и отключите перенос слов в третьей ячейке первой строки's [`Cell`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/).
4. Сохраните [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) в выходной PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddBorders(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 5, 5, 5));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add();
    row1->get_Cells()->idx_get(2)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(u"col3 with large text string"));
    row1->get_Cells()->idx_get(2)->set_IsWordWrapped(false);

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

## Размещение и размеры таблицы

### Установка отступов таблицы и заполнение ячеек

Отступы таблицы контролируют пространство вокруг таблицы, в то время как заполнение ячеек задает расстояние между границами ячеек и их содержимым.

1. Создайте трехколоночную [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с внешними и внутренними границами ячеек.
2. Используйте [`MarginInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/) для установки внешнего отступа таблицы и отступа по умолчанию для ячеек независимо.
3. Заполните две строки, отключите перенос в третьей ячейке первой строки, и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddMarginsOrPadding(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 10, 5, 15));
    table->set_Margin(MakeObject<MarginInfo>(3, 3, 3, 3));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add();
    row1->get_Cells()->idx_get(2)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(u"col3 with large text string"));
    row1->get_Cells()->idx_get(2)->set_IsWordWrapped(false);

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

### Подгоните столбцы под доступную ширину

Автоматическое изменение размера столбцов подгоняет трехстолбцовую таблицу под доступную ширину страницы.

1. Добавьте трехстолбцовую [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) на страницу и укажите начальные ширины столбцов.
2. Установите режим [`ColumnAdjustment`](https://reference.aspose.com/pdf/cpp/aspose.pdf/columnadjustment/) на `AutoFitToWindow`.
3. Установите границы и отступы, заполните две строки и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AutoFit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_ColumnAdjustment(ColumnAdjustment::AutoFitToWindow);
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 5, 5, 5));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add(u"col3");
    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

### Объедините объединенные заголовки с повторяющимися столбцами

Цветные ячейки заголовка охватывают несколько столбцов в широкой таблице, первые два столбца которой повторяются при разбиении.

1. Добавьте [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) на страницу, настройте вертикальное разбиение и установите первые два столбца для повторения.
2. Установите стандартный [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) для ячеек и создайте заголовок с цветными ячейками, охватывающими два или три столбца.
3. Добавьте три строки по 17 ячеек каждая и сохраните PDF.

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
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>

using namespace System;
using namespace Aspose::Pdf;

void AddTableHideBorders(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::Vertical);
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));
    table->set_RepeatingColumnsCount(2);
    page->get_Paragraphs()->Add(table);

    auto row = table->get_Rows()->Add();
    auto cell = row->get_Cells()->Add(u"header 1");
    cell->set_ColSpan(2);
    cell->set_BackgroundColor(Color::get_LightGray());
    row->get_Cells()->Add(u"header 3");
    auto cell2 = row->get_Cells()->Add(u"header 4");
    cell2->set_ColSpan(2);
    cell2->set_BackgroundColor(Color::get_LightBlue());
    row->get_Cells()->Add(u"header 6");
    auto cell3 = row->get_Cells()->Add(u"header 7");
    cell3->set_ColSpan(2);
    cell3->set_BackgroundColor(Color::get_LightGreen());
    auto cell4 = row->get_Cells()->Add(u"header 9");
    cell4->set_ColSpan(3);
    cell4->set_BackgroundColor(Color::get_LightCoral());
    for (int i = 12; i < 18; i++)
    {
        row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
    }

    for (int rowCounter = 0; rowCounter < 3; rowCounter++)
    {
        auto row1 = table->get_Rows()->Add();
        for (int i = 1; i < 18; i++)
        {
            row1->get_Cells()->Add(String(u"col ") + String::Format(u"{0}", rowCounter) + String(u", ") +
                                   String::Format(u"{0}", i));
        }
    }
    document->Save(outputFile);
}
```

### Округлите углы таблицы

Радиус 15 пунктов округляет внешние углы таблицы PDF.

1. Создайте [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) и настройте [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) с радиусом угла 15 пунктов.
2. Установите стиль углов таблицы на `Round` и назначьте границу.
3. Добавьте 10 строк по три ячейки в каждой, прикрепите таблицу к странице и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderCornerStyle.h>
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

using namespace System;
using namespace Aspose::Pdf;

void CreateTableWithRoundCorner(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    auto borderInfo = MakeObject<BorderInfo>(BorderSide::All);
    borderInfo->set_RoundedBorderRadius(15);
    table->set_CornerStyle(BorderCornerStyle::Round);
    table->set_Border(borderInfo);
    for (int rowCount = 0; rowCount < 10; rowCount++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 1)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 2)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 3)"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## Добавление отформатированного контента в ячейки

### Добавление фрагментов LaTeX в ячейки

Фрагменты LaTeX отображаются внутри ячеек сгенерированной таблицы PDF.

1. Создайте таблицу [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с светло-серыми внешними и внутренними границами ячеек.
2. Добавьте девять строк и вставьте [`TeXFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) в каждую из трех ячеек для отображения форматированного текста.
3. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AddLatexFragments(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto table = MakeObject<Table>();
	table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray()));
	table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray()));
	for (int rowCount = 1; rowCount < 10; rowCount++)
	{
		auto row = table->get_Rows()->Add();
		row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TeXFragment>(
			String(u"Column $\\mathbf{(") + String::Format(u"{0}", rowCount) + String(u", 1)}$")));
		row->get_Cells()->Add()->get_Paragraphs()->Add(
			MakeObject<TeXFragment>(String(u"Column \\tiny{(") +String::Format(u"{0}", rowCount) + String(u", 2)}$")));
		row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TeXFragment>(
			String(u"Column $\\underline{(") + String::Format(u"{0}", rowCount) + String(u", 3)}$")));
	}
	page->get_Paragraphs()->Add(table);
	document->Save(outputFile);
}
```

## Таблица управления страницами

### Начать выбранные строки таблицы на новой странице

Выбранные строки в двухколоночной таблице начинаются на новой странице.

1. Создайте двухколоночную [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с красными границами.
2. Заполнить 201 строку и вызвать [`Row::set_IsInNewPage()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/row/set_isinnewpage/) на индексах строк 10, 20 и т.д. до 200.
3. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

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
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void InsertPageBreak(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));
    table->set_ColumnWidths(u"100 100");
    for (int counter = 0; counter < 201; counter++)
    {
        auto row = MakeObject<Row>();
        table->get_Rows()->Add(row);
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String(u"Cell ") + String::Format(u"{0}", counter) + String(u", 0")));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String(u"Cell ") + String::Format(u"{0}", counter) + String(u", 1")));
        if (counter % 10 == 0 && counter != 0)
        {
            row->set_IsInNewPage(true);
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### Начать вторую таблицу на новой странице

На ландшафт PDF, вторая таблица начинается на новой странице.

1. Установите [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) страницы по умолчанию в ландшафте с полями 37 пунктов и добавьте страницу.
2. Добавьте двухколоночную [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с 120 строками фиксированной высоты, затем создайте вторую таблицу с 10 строками.
3. Вызовите [`BaseParagraph::set_IsInNewPage()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/set_isinnewpage/) для второй таблицы, добавьте ее в тот же набор абзацев и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTableOnNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(37);
    document->get_PageInfo()->get_Margin()->set_Right(37);
    document->get_PageInfo()->get_Margin()->set_Top(37);
    document->get_PageInfo()->get_Margin()->set_Bottom(37);
    document->get_PageInfo()->set_IsLandscape(true);

    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"50 100");
    for (int i = 1; i < 121; i++)
    {
        auto row = table->get_Rows()->Add();
        row->set_FixedRowHeight(15);
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 1"));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 2"));
    }
    page->get_Paragraphs()->Add(table);

    auto table1 = MakeObject<Table>();
    table1->set_ColumnWidths(u"100 100");
    for (int i = 1; i < 11; i++)
    {
        auto row = table1->get_Rows()->Add();
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 3"));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 4"));
    }
    table1->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table1);
    document->Save(outputFile);
}
```

### Повторять заголовочные строки на всех страницах

Первая и вторая строки служат заголовками и повторяются на каждой следующей странице.

1. Установите режим [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) разрыва на `Vertical` и настройте первые две строки для повторения.
2. Используйте [`TextState`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) для применения стиля повторяющимся строкам с шрифтом Times New Roman 12 пунктов. Убедитесь, что шрифт доступен в среде выполнения.
3. Добавьте две строки заголовков с разными цветами фона, затем добавьте 100 строк данных.
4. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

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
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddRepeatingRows(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::Vertical);
    table->set_RepeatingRowsCount(2);
    auto textState = MakeObject<TextState>();
    textState->set_FontSize(12);
    textState->set_Font(FontRepository::FindFont(u"Times New Roman"));
    textState->set_ForegroundColor(Color::get_Red());
    table->set_RepeatingRowsStyle(textState);
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1, Color::get_Black()));

    auto headerRow1 = table->get_Rows()->Add();
    headerRow1->get_Cells()->Add(u"Header 1-1");
    headerRow1->get_Cells()->Add(u"Header 1-2");
    headerRow1->get_Cells()->Add(u"Header 1-3");
    for (auto cell : headerRow1->get_Cells())
    {
        cell->set_BackgroundColor(Color::get_LightGray());
    }
    auto headerRow2 = table->get_Rows()->Add();
    headerRow2->get_Cells()->Add(u"Header 2-1");
    headerRow2->get_Cells()->Add(u"Header 2-2");
    headerRow2->get_Cells()->Add(u"Header 2-3");
    for (auto cell : headerRow2->get_Cells())
    {
        cell->set_BackgroundColor(Color::get_LightBlue());
    }
    for (int i = 1; i < 101; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-1"));
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-2"));
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-3"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### Повторять столбцы при горизонтальном разбиении таблицы

Когда широкая таблица разбивается на секции на ландшафтной странице А5, настроенные столбцы повторяются.

1. Добавьте ландшафтную страницу А5 и создайте [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с режимом `VerticalInSamePage`.
2. Используйте `AutoFitToContent` и установите первые пять столбцов для повторения.
3. Заполните 17 столбцов в строке заголовка и пять строк данных, заштрихуйте повторяющиеся столбцы и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>

using namespace System;
using namespace Aspose::Pdf;

void AddRepeatingColumns(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(PageSize::get_A5()->get_Height(), PageSize::get_A5()->get_Width());
    auto border = MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray());
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::VerticalInSamePage);
    table->set_ColumnAdjustment(ColumnAdjustment::AutoFitToContent);
    table->set_RepeatingColumnsCount(5);
    table->set_Border(border);
    table->set_DefaultCellBorder(border);
    page->get_Paragraphs()->Add(table);

    auto row = table->get_Rows()->Add();
    for (int i = 1; i < 6; i++)
    {
        auto cell = row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
        cell->set_BackgroundColor(Color::get_LightGray());
    }
    for (int i = 6; i < 18; i++)
    {
        row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
    }

    for (int rowCounter = 1; rowCounter < 6; rowCounter++)
    {
        row = table->get_Rows()->Add();
        for (int i = 1; i < 6; i++)
        {
            auto cell = row->get_Cells()->Add(String(u"cell ") + String::Format(u"{0}", rowCounter) +
                                              String(u",") + String::Format(u"{0}", i));
            cell->set_BackgroundColor(Color::get_LightGray());
        }
        for (int i = 6; i < 18; i++)
        {
            row->get_Cells()->Add(String(u"cell ") + String::Format(u"{0}", rowCounter) + String(u",") +
                                  String::Format(u"{0}", i));
        }
    }
    document->Save(outputFile);
}
```

### Поверните текст внутри ячеек таблицы

Четыре смежные ячейки отображают центрированный текст под углами 0, 90, 180 и 270 градусов.

1. Создайте обрамленный [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) и добавьте одну [`Row`](https://reference.aspose.com/pdf/cpp/aspose.pdf/row/) с минимальной высотой 200 пунктов.
2. Добавьте четыре ячейки и центрируйте [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) в каждой из них.
3. Установите вращение [`TextFragmentState`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) на 0, 90, 180 и 270 градусов соответственно.
4. Добавьте таблицу в коллекцию [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы и сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotatedTextTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    auto row = table->get_Rows()->Add();
    row->set_MinRowHeight(200);
    for (int cellCount = 0; cellCount < 4; cellCount++)
    {
        auto cell = row->get_Cells()->Add();
        auto textFragment =
            MakeObject<TextFragment>(String(u"Cell 1 ") + String::Format(u"{0}", (cellCount - 1)));
        textFragment->get_TextState()->set_Rotation(90 * cellCount);
        textFragment->set_HorizontalAlignment(HorizontalAlignment::Center);
        cell->get_Paragraphs()->Add(textFragment);
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## См. также темы таблиц

- [Работа с таблицами](/pdf/ru/cpp/working-with-tables/)
- [Извлечение таблиц](/pdf/ru/cpp/extract-table-from-existing-pdf-document/)
- [Интеграция таблиц с источниками данных](/pdf/ru/cpp/integrate-table/)
- [Обработка таблиц](/pdf/ru/cpp/manipulate-tables-in-existing-pdf/)
- [Удаление таблиц](/pdf/ru/cpp/remove-tables-from-existing-pdf/)
