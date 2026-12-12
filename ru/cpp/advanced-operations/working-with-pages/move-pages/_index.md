---
title: "Перемещение PDF-страниц на C++"
linktitle: "Перемещение страниц"
type: docs
weight: 80
url: /ru/cpp/move-pages/
description: "Переместите страницы в новый PDF или переместите страницу в конец своего исходного документа с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Перенесите PDF-страницы и переупорядочьте документ на C++"
Abstract: "Изучите, как переместить одну или несколько страниц в новый PDF с помощью Aspose.PDF for C++. Другой пример перемещает вторую страницу в конец своего исходного документа."
---

Переместите страницы в новый PDF или переместите страницу в конец своего исходного документа с помощью Aspose.PDF for C++.

## Перемещение страницы в новый документ

Укажите различные пути sourceOutputFile и outputFile. Входной файл должен содержать страницу 2.

1. Откройте входной файл PDF и создайте целевой файл [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) для копирования страницы 2 в целевой файл.
1. Вызовите [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) для удаления страницы 2 из исходного файла.
1. Сохраните измененный исходный и целевой файлы в отдельные пути с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

Используйте файл PDF с не менее чем двумя страницами и различными путями вывода.

1. Откройте входной файл PDF и создайте целевой файл [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Копировать страницы 1 и 2 в назначение с помощью [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Сохраните назначение с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Передайте выбранный массив страниц в [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) на источнике.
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

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте копию страницы 2 с помощью [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Удалите исходную страницу 2 с [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
