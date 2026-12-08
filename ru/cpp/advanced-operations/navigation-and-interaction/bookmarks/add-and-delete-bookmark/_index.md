---
title: "Добавление и удаление закладок PDF на C++"
linktitle: "Добавление и удаление закладки"
type: docs
weight: 10
url: /ru/cpp/add-and-delete-bookmark/
description: "Создать закладки и иерархии контуров «родитель‑ребёнок» и удалить одну или все закладки с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать и удалить иерархии закладок PDF в C++"
Abstract: "Использовать OutlineItemCollection и OutlineCollection для добавления и удаления закладок PDF. Примеры создают назначение страницы, строят иерархию «родитель‑ребёнок» и удаляют закладки по названию или удаляют полностью дерево контура."
---

Закладки PDF являются элементами дерева контура документа. В этих примерах добавляется закладка, указывающая на страницу 1, создаётся иерархия «родитель‑ребёнок» и удаляются элементы контура.

Настройте SDK Aspose.PDF for C++ и создайте выходной каталог перед запуском примеров, сохраняющих файл. Фрагменты сохраняют исходные include‑ы, параметры функций, координаты и настройки действий, при этом заголовок запуска проекта опущен.

## Добавление закладки

Создать жирную, курсивную закладку Test Outline, ссылающуюся на страницу 1.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) в дереве оглавления документа.
1. Установите его заголовок, флаг курсив и флаг жирный.
1. Назначить [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/), указывающий на страницу 1.
1. Добавьте элемент с помощью [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Test Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);
    pdfOutline->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(1)));

    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## Добавление дочерней закладки

Создать родительский контур с вложенным дочерним контуром, оба полужирные и курсивом. Этот пример создает иерархию без указания назначения или действия для любого из элементов.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте родительский и дочерний объекты [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/).
1. Установите их заголовки и стили текста.
1. Добавьте дочерний элемент к родительскому с помощью [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/).
1. Добавьте родительский элемент в документ [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddChildBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Parent Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);

    auto pdfChildOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfChildOutline->set_Title(u"Child Outline");
    pdfChildOutline->set_Italic(true);
    pdfChildOutline->set_Bold(true);

    pdfOutline->Add(pdfChildOutline);
    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## Удаление закладки по заголовку

Удалить запись оглавления с именем Child Outline, используя перегрузку на основе названия.

1. Откройте вход PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите документ [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. Вызовите [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) с Child Outline.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete(u"Child Outline");
    document->Save(outputFile);
}
```

## Удаление всех закладок

Удалить записи оглавления документа, используя перегрузку Delete() без аргументов.

1. Откройте вход PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) в коллекции контуров документа.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete();
    document->Save(outputFile);
}
```
