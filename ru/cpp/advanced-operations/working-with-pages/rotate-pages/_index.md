---
title: "Повернуть PDF-страницы в C++"
linktitle: "Повернуть страницы"
type: docs
weight: 90
url: /ru/cpp/rotate-pages/
description: "Установить поворот каждой PDF-страницы на 90 градусов с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установить поворот каждой PDF-страницы на 90 градусов в C++"
Abstract: "Изучите, как проходить по PDF-документу и устанавливать поворот каждой страницы с помощью Aspose.PDF for C++. В примере каждая страница получает поворот на 90 градусов и сохраняется результат."
---

Установить поворот каждой PDF-страницы на 90 градусов с помощью Aspose.PDF for C++.

## Поворот всех страниц на 90 градусов

Пример устанавливает абсолютное значение поворота в 90 градусов, а не добавляет 90 градусов к существующему повороту.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройдите по каждому [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Установите Rotate в on90 из [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
