---
title: "Подсчитайте артефакты нумерации страниц PDF в C++"
linktitle: "Подсчет артефактов"
type: docs
weight: 40
url: /ru/cpp/counting-artifacts/
description: "Подсчет водяных знаков, фонов, элементов заголовка и нижнего колонтитула, а также артефактов нумерации страниц на первой странице PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Подсчет артефактов нумерации страниц PDF по подтипам на языке C++"
Abstract: "Фильтрация первой коллекции артефактов страницы для получения записей, относящихся к нумерации страниц, и подсчет четырех стандартных подтипов. Функция выводит нули для отсутствующих подтипов и не модифицирует, ни сохраняет PDF."
---

Проверка первой коллекции артефактов страницы и подсчет подтипов Watermark (Водяной знак), Background (Фон), Header (Заголовок) и Footer (Нижний колонтитул). Другие типы и подтипы артефактов пропускаются.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Подсчет артефактов нумерации страниц по подтипам

Инициализация четырех счетчиков, пропуск артефактов, тип которых не является Pagination (Нумерация страниц), и инкрементация соответствующего счетчика для каждого распознанного подтипа. Вывод подсчитанных значений без сохранения измененной версии PDF.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Последовательно пройтись по коллекции первой страницы [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) и пропустить артефакты, не относящиеся к нумерации страниц.
1. Включить [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) для подсчета водяных знаков, фонов, заголовков и нижних колонтитулов.
1. Распечатайте четыре счетчика.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## Смежные темы артефактов

- [Извлечь сведения о водяном знаке](/pdf/ru/cpp/extract-watermarks/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Удалить фон](/pdf/ru/cpp/remove-backgrounds/)
- [Удалить заголовки и подвалы](/pdf/ru/cpp/remove-headers-footers/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
