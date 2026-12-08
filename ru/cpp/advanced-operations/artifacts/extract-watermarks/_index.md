---
title: "Извлечение деталей водяного знака PDF в C++"
linktitle: "Извлечение деталей водяного знака"
type: docs
weight: 50
url: /ru/cpp/extract-watermarks/
description: "Прочитать текст и прямоугольник артефактов пагинации водяного знака на первой странице PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Проверить текст и границы водяного знака PDF в C++"
Abstract: "Прочитать свойства артефактов водяного знака на первой странице PDF. Пример выводит текст и ограничивающие прямоугольники для артефактов пагинации с подтипом Watermark."
---

Этот пример проверяет только страницу 1. Он выводит свойства соответствующих артефактов водяного знака, а не экспортирует изображения водяного знака или создает отдельный PDF.

Входной PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь для записи вывода в примерах, сохраняющих PDF.

## Чтение текста водяного знака и границы

Вывести текст и границы для совпадающих артефактов пагинации первой страницы. Фильтр выбирает только подтип Watermark.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перебрать [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) на первой странице.
1. Фильтровать с использованием [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
1. Выведите [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) и [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## Связанные темы артефактов

- [Добавить водяные знаки](/pdf/ru/cpp/add-watermarks/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Работать с PDF артефактами](/pdf/ru/cpp/artifacts/)
