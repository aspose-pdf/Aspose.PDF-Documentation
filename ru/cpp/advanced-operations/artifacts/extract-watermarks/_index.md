---
title: "Извлечение сведений о водяных знаках из PDF на C++"
linktitle: "Сведения о водяных знаках"
type: docs
weight: 50
url: /ru/cpp/extract-watermarks/
description: "Считать текст и прямоугольник артефактов водяного знака для нумерации страниц на первой странице PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Проверить PDF текст и границы водяного знака на C++"
Abstract: "Считать свойства артефакта водяного знака на первой странице PDF. В примере выводятся текст и ограничивающие прямоугольники артефактов нумерации страниц подтипа Watermark («Водяной знак»)."
---

Этот пример проверяет только страницу 1. Он выводит свойства соответствующих водяных знаков, а не экспортирует изображения водяных знаков и не создает отдельный PDF.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Считывание текста и границ водяного знака

Вывод текста и границ для первых совпадающих артефактов на первой странице. Фильтр выбирает только подтип Watermark.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Переберите [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) на первой странице.
1. Отфильтруйте артефакты с использованием [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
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

## Смежные темы артефактов

- [Добавление водяных знаков](/pdf/ru/cpp/add-watermarks/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
