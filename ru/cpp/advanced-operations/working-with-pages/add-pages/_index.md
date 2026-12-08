---
title: "Добавление страниц PDF в C++"
linktitle: "Добавление страниц"
type: docs
weight: 10
url: /ru/cpp/add-pages/
description: "Добавить пустые страницы, вставить страницу в определённую позицию или скопировать страницу из другого PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавлять, вставлять и копировать страницы в PDF в C\\u002B\\u002B"
Abstract: "Узнайте, как добавить пустую страницу PDF или вставить её в указанную позицию с помощью Aspose.PDF for C++. Отдельный пример копирует страницу из другого документа PDF."
---

Добавить пустые страницы, вставить страницу в определённую позицию или скопировать страницу из другого PDF с помощью Aspose.PDF for C++.

## Добавление пустой страницы в конец

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) в документе [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## Вставка пустой страницы

Используйте ввод PDF как минимум с одной страницей.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) в [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) на позиции 2.
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## Копирование страницы из другого документа

Вывод содержит новую текстовую страницу, за которой следует скопированная страница.

1. Создайте вывод [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и открыть ввод PDF.
1. Добавьте первую страницу с [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Вызовите [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), чтобы добавить страницу 1 из ввода PDF.
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
