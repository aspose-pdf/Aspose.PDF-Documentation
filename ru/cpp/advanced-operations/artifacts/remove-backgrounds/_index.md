---
title: "Удаление артефактов фона PDF в C++"
linktitle: "Удаление фонов"
type: docs
weight: 80
url: /ru/cpp/remove-backgrounds/
description: "Удалить артефакты пагинации фона с первой страницы PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить артефакты пагинации фона в C\\u002B\\u002B"
Abstract: "Удалить артефакты, классифицированные как пагинация и фон, со страницы 1. Пример проходит в обратном порядке по коллекции артефактов перед сохранением документа."
---

Пример обрабатывает только первую страницу и удаляет артефакты, у которых Type — Pagination, а Subtype — Background. Содержание, похожее на фон, хранящееся как обычный текст страницы, изображения или аннотации, не попадает под этот фильтр.

Входной PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь для вывода с правом записи в примерах, сохраняющих PDF.

## Удаление артефактов фона

Удалить артефакты пагинации с подтипом Background со страницы 1. Обратная итерация предотвращает пропуск элементов, когда коллекция уменьшается.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первую страницу коллекции [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Итерировать назад от [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) до индекса 1.
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) на наличие пагинации и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) на наличие фона.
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


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Связанные темы артефактов

- [Добавить фоны](/pdf/ru/cpp/add-backgrounds/)
- [Работать с PDF артефактами](/pdf/ru/cpp/artifacts/)
