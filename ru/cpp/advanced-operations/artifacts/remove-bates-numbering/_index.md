---
title: "Удаление нумерации Бейтса из PDF на C++"
linktitle: "Удаление нумерации Бейтса"
type: docs
weight: 100
url: /ru/cpp/remove-bates-numbering/
description: "Удалить нумерацию Бейтса из коллекции страниц документа с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить идентификаторы Бейтса со страниц PDF в C++"
Abstract: "Передать все страницы документа в PageCollectionExtensions::DeleteBatesNumbering и сохранить результат. Операция направлена на устранение нумерации Бейтса, а не на произвольный текст номеров страниц."
---

Передайте всю коллекцию страниц документа в функцию DeleteBatesNumbering(). В отличие от примеров артефактов первой страницы, эта функция обрабатывает нумерацию Бейтса для всего документа.

Настройте SDK и выберите путь для записи вывода.

## Удаление нумерации Бейтса

Удаление нумерации Бейтса с помощью метода расширения коллекции страниц.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Передайте страницы документа в [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## Смежные темы артефактов

- [Добавление номерации Бейтса](/pdf/ru/cpp/add-bates-numbering/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
