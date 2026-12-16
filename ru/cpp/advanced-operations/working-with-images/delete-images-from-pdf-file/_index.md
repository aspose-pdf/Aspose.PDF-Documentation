---
title: "Удаление ресурса изображения со страницы PDF на C++"
linktitle: "Удаление изображения"
type: docs
weight: 20
url: /ru/cpp/delete-images-from-pdf-file/
description: "Удалите первый ресурс изображения с первой PDF-страницы с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалите встроенный ресурс изображения из PDF на C++"
Abstract: "Изучите, как удалить ресурс изображения с PDF-страницы с помощью Aspose.PDF for C++. Пример удаляет первое изображение с первой страницы и сохраняет измененный документ."
---

Удалите первый ресурс изображения с первой PDF-страницы с помощью Aspose.PDF for C++.

## Удаление первого ресурса изображения

PDF должен содержать страницу 1 и, по крайней мере, один ресурс изображения на этой странице. В этом примере не производится итерация по каждой странице или каждому изображению.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите страницу 1 и получите ее [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Вызовите [Удалить(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) на коллекции изображений.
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
