---
title: "Удаление страниц PDF на C++"
linktitle: "Удаление страниц"
type: docs
weight: 50
url: /ru/cpp/delete-pages/
description: "Удалите одну страницу или выбранное множество страниц из PDF-документа с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удаление одной или нескольких страниц из PDF в C++"
Abstract: "Изучите, как удалить одну PDF-страницу или выбранный набор страниц с Aspose.PDF for C++. Сохраните измененный документ после удаления указанных страниц."
---

Удалите одну страницу или выбранное множество страниц из PDF-документа с помощью Aspose.PDF for C++.

## Удаление одной страницы

Входной PDF должен содержать страницу 2.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) на [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) для страницы 2.
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## Удаление нескольких страниц

Входной PDF должен содержать как минимум четыре страницы.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте массив, содержащий номера страниц 2, 3 и 4.
1. Передайте массив функции [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) на [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
