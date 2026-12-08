---
title: "Подсчитать артефакты пагинации PDF в C++"
linktitle: "Подсчёт артефактов"
type: docs
weight: 40
url: /ru/cpp/counting-artifacts/
description: "Подсчитать артефакты пагинации: водяной знак, фон, заголовок и нижний колонтитул на первой странице PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Подсчитать артефакты пагинации PDF по подтипу в C++"
Abstract: "Отфильтровать коллекцию артефактов первой страницы, оставив только записи пагинации, и подсчитать четыре стандартных подтипа. Функция выводит ноль для отсутствующих подтипов и не изменяет и не сохраняет PDF."
---

Проанализировать коллекцию артефактов первой страницы и подсчитать подтипы Водяного знака, Фона, Заголовка и Нижнего колонтитула. Другие типы артефактов и подтипы пропускаются.

Вводный PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь вывода с правом записи для примеров, сохраняющих PDF.

## Считать артефакты пагинации по подтипу

Инициализировать четыре счетчика, пропустить артефакты, тип которых не Pagination, и увеличить счетчик для каждого распознанного подтипа. Вывести подсчеты без сохранения изменённого PDF.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройтись по коллекции первой страницы [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) и пропустить артефакты, не являющиеся Pagination.
1. Переключиться на [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) для подсчёта Watermark, Background, Header и Footer.
1. Выведите четыре счётчика.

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

## Связанные темы артефактов

- [Извлечь детали водяных знаков](/pdf/ru/cpp/extract-watermarks/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Удалить фоны](/pdf/ru/cpp/remove-backgrounds/)
- [Удалить заголовки и нижние колонтитулы](/pdf/ru/cpp/remove-headers-footers/)
- [Работать с артефактами PDF](/pdf/ru/cpp/artifacts/)
