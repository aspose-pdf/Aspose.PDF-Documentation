---
title: "Удаление изображений из PDF в C++"
linktitle: "Удаление изображений"
type: docs
weight: 20
url: /ru/cpp/delete-images-from-pdf-file/
description: "Удалить первый ресурс изображения с первой страницы PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить встроенный ресурс изображения из PDF в C++"
Abstract: "Узнайте, как удалить ресурс изображения со страницы PDF с помощью Aspose.PDF for C++. Пример удаляет первое изображение с первой страницы и сохраняет изменённый документ."
---

Удалить первый ресурс изображения с первой страницы PDF, используя Aspose.PDF for C++.

## Удаление первого ресурса изображения

PDF должен содержать страницу 1 и как минимум один ресурс изображения на этой странице. Этот пример не проходит через каждую страницу или изображение.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите страницу 1 и извлеките её [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Вызовите [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) над коллекцией изображений.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
