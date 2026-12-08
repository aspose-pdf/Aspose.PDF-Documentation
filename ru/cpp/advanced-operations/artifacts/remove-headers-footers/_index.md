---
title: "Удаление артефактов заголовка и нижнего колонтитула PDF в C++"
linktitle: "Удаление заголовков и нижних колонтитулов"
type: docs
weight: 110
url: /ru/cpp/remove-headers-footers/
description: "Удалить артефакты пагинации заголовка и нижнего колонтитула с первой страницы PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить артефакты пагинации заголовка и нижнего колонтитула PDF в C++"
Abstract: "Удалить артефакты первой страницы, классифицированные как Пагинация с подтипом Заголовок или Нижний колонтитул. Пример сохраняет остальные классификации артефактов и обычное содержимое страниц."
---

В примере обрабатывается только страница 1 и удаляются артефакты пагинации с подтипом Заголовок или Нижний колонтитул. Текст, изображения или аннотации, которые лишь выглядят как заголовок или нижний колонтитул, не выбираются этим фильтром.

Входной PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь вывода с правом записи для примеров, сохраняющих PDF.

## Удаление артефактов заголовка и нижнего колонтитула

Удалить артефакты пагинации заголовка и нижнего колонтитула с первой страницы. Другие типы и подтипы артефактов оставляются в коллекции.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первую страницу коллекции [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Итерировать назад от [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) до индекса 1.
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) на наличие пагинации и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) на наличие заголовка или нижнего колонтитула.
1. Удалите совпадения с [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Связанные темы артефактов

- [Добавить заголовки и колонтитулы](/pdf/ru/cpp/artifacts-header-footer/)
- [Работать с PDF артефактами](/pdf/ru/cpp/artifacts/)
