---
title: "Получение, обновление и раскрытие закладок PDF на C++"
linktitle: "Получение, обновление и раскрытие закладок"
type: docs
weight: 20
url: /ru/cpp/get-update-and-expand-bookmark/
description: "Считать заголовки закладок, стили и номера страниц, обновить дочернюю закладку и раскрыть верхнеуровневые структуры с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Проанализировать цели структуры PDF и обновить отображение закладки в C++"
Abstract: "Считать свойства закладок и номера целевых страниц с помощью Aspose.PDF for C++. В примерах также обновляется первая дочерняя закладка и настраивается документ на отображение раскрытых верхнеуровневых структур."
---

Используйте эти примеры для анализа свойств структуры или изменения существующих закладок. Пример обновления требует наличия первой верхнеуровневой записи с хотя бы одной дочерней.

Настройте Aspose.PDF for C++ SDK и создайте выходную директорию перед запуском примеров, сохраняющих файл. Фрагменты сохраняют подключенные исходные файлы, параметры функций, координаты и настройки действий, при этом заголовок редактора проекта опущен.

## Чтение закладок верхнего уровня

Вывести заголовок каждого bookmarks верхнего уровня, а также флаги курсива, полужирности и цвет.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выполните перебор индексов [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/), начиная с единицы.
1. Считайте и выведите заголовок и свойства стиля [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## Чтение дочерних закладок

Вывести свойства bookmarks верхнего уровня, а также те же свойства для их непосредственных дочерних элементов. В данном примере рекурсия в более глубокие уровни не выполняется.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выполните перебор [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/) документа.
1. Прочитайте каждый [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) и распечатайте его заголовок и стиль.
1. Перечислите непосредственных потомков элемента и распечатайте их свойства.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## Чтение номеров страниц закладок

Используйте PdfBookmarkEditor для извлечения закладок и распечатайте заголовок, целевую страницу и действие. Отступ формируется на основе уровня каждой закладки.

1. Создайте [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) и привяжите входной PDF.
1. Вызовите [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/).
1. Прочитайте каждый уровень [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/), заголовок, номер страницы и действие, а затем распечатайте их.
1. Закройте [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## Обновление дочерней закладки

Выбрать первый дочерний элемент первой верхнеуровневой закладки, переименовать его в «Обновлённая структура» и включить полужирное и курсивное форматирование текста. Входные данные должны содержать указанную иерархию.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) из дерева структуры документа.
1. Выберите его первый дочерний элемент с помощью [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/).
1. Установите заголовок дочернего элемента, флаг курсива и флаг полужирного начертания.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## Раскрытие закладок верхнего уровня

Установить режим отображения страниц документа на UseOutlines и отметить каждую верхнеуровневую закладку как открытую. В примере рекурсивная установка параметра Open для всех дочерних элементов не выполняется.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Установите [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) в UseOutlines.
1. Выполните итерацию по элементам верхнего уровня [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/).
1. Установите [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) в true для каждого элемента.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
