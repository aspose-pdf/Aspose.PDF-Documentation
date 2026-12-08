---
title: "Извлечение PDF-страниц на C++"
linktitle: "Извлечение страниц"
type: docs
weight: 60
url: /ru/cpp/extract-pages/
description: "Скопируйте выбранные PDF-страницы в новый документ, сохраняя входной файл с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Скопировать выбранные PDF-страницы в отдельные документы на C++"
Abstract: "Узнайте, как извлечь одну или несколько PDF-страниц в новый документ с помощью Aspose.PDF for C++. Примеры копируют выбранные страницы, сохраняя входной файл."
---

Скопируйте выбранные PDF-страницы в новый документ, сохраняя входной файл с помощью Aspose.PDF for C++.

## Извлечение одной страницы

Входной PDF должен содержать страницу 2. Источник документ не изменяется.

1. Откройте входной PDF и создайте выходной [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) для копирования страницы 2 в выходной документ.
1. Сохраните выходной документ с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## Извлечение нескольких страниц

Вход PDF должен содержать как минимум три страницы.

1. Откройте входной PDF и создайте выходной [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте массив, содержащий номера страниц 2 и 3.
1. Вызовите [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) для каждой выбранной страницы в указанном порядке.
1. Сохраните выходной документ с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
