---
title: "Удаление нумерации Bates PDF в C++"
linktitle: "Удаление нумерации Bates"
type: docs
weight: 100
url: /ru/cpp/remove-bates-numbering/
description: "Удалить нумерацию Bates из коллекции страниц документа, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить идентификаторы Bates со страниц PDF в C++."
Abstract: "Передать все страницы документа в PageCollectionExtensions::DeleteBatesNumbering и сохранить результат. Операция направлена на нумерацию Bates, а не на произвольный текст номера страницы."
---

Передать всю коллекцию страниц документа в DeleteBatesNumbering(). В отличие от примеров с артефактами первой страницы, эта функция обрабатывает нумерацию Bates по всему документу.

Настройте SDK и выберите путь для записи вывода.

## Удаление нумерации Бейтса

Удалить нумерацию Бейтса с помощью метода расширения коллекции страниц.

1. Откройте ввод PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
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

## Связанные темы артефактов

- [Добавить нумерацию Бейтса](/pdf/ru/cpp/add-bates-numbering/)
- [Работать с артефактами PDF](/pdf/ru/cpp/artifacts/)
