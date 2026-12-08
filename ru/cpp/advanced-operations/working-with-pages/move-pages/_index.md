---
title: "Перемещение PDF-страниц в C++"
linktitle: "Перемещение страниц"
type: docs
weight: 80
url: /ru/cpp/move-pages/
description: "Переместить страницы в новый PDF или переместить страницу в конец ее исходного документа с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Перенос PDF-страниц и изменение порядка страниц в C++"
Abstract: "Изучите, как переместить одну или несколько страниц в новый PDF с Aspose.PDF for C++. Другой пример перемещает вторую страницу в конец исходного документа."
---

Переместить страницы в новый PDF или переместить страницу в конец ее исходного документа с помощью Aspose.PDF for C++.

## Перемещение страницы в новый документ

Укажите различные пути sourceOutputFile и outputFile. Входной файл должен содержать страницу 2.

1. Откройте входной PDF и создайте целевой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), чтобы скопировать страницу 2 в целевой документ.
1. Вызовите [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/), чтобы удалить страницу 2 из исходного документа.
1. Сохраните измененный исходный и целевой документы в отдельные пути с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## Перемещение нескольких страниц в новый документ

Используйте PDF с хотя бы двумя страницами и разными путями для вывода.

1. Откройте входной PDF и создайте целевой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Скопируйте страницы 1 и 2 в целевой документ с помощью [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Сохраните целевой документ с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Передайте выбранный массив страниц [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) на источнике.
1. Сохраните измененный источник в sourceOutputFile с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## Перемещение страницы 2 в конец

В этом примере страница 2 перемещается в конец; она не принимает произвольную позицию назначения.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте копию страницы 2 с помощью [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Удалите исходную страницу 2 с [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
