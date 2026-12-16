---
title: "Добавление PDF-страниц на C++"
linktitle: "Добавление страниц"
type: docs
weight: 10
url: /ru/cpp/add-pages/
description: "Добавьте пустые страницы, вставьте страницу в определенное положение или скопируйте страницу из другого PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавление, вставка и копирование страниц в PDF-файлы на C++"
Abstract: "Изучите, как добавить пустую PDF-страницу или вставить ее в указанное положение с помощью Aspose.PDF for C++. Отдельный пример копирует страницу из другого PDF-документа."
---

Добавьте пустые страницы, вставьте страницу в определенное положение или скопируйте страницу из другого PDF с помощью Aspose.PDF for C++.

## Добавление пустой страницы в конец

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) на документе [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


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

Использование входного PDF с хотя бы одной страницей.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) на [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) в позиции 2.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

1. Создайте выходной [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и откройте входной PDF.
1. Добавьте первую страницу с [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Вызовите [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) для добавления страницы 1 из входного PDF.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
