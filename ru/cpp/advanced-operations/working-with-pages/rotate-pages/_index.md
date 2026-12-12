---
title: "Поверните PDF-страницы в C++"
linktitle: "Повернуть страницы"
type: docs
weight: 90
url: /ru/cpp/rotate-pages/
description: "Установите поворот каждой PDF-страницы на 90 градусов с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установите поворот каждой PDF-страницы на 90 градусов в C++"
Abstract: "Изучите, как пройти по PDF-документу и установить поворот каждой страницы с помощью Aspose.PDF for C++. В примере каждая страница получает поворот на 90 градусов и сохраняется результат."
---

Установите поворот каждой PDF-страницы на 90 градусов с помощью Aspose.PDF for C++.

## Установка поворота всех страниц на 90 градусов

В примере устанавливается абсолютное значение поворота на 90 градусов, а не добавляется 90 градусов к существующему повороту.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выполните итерацию по каждой [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Установите вращение на 90 градусов из [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
