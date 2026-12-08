---
title: "Удаление артефактов водяного знака PDF в C++"
linktitle: "Удаление водяных знаков"
type: docs
weight: 90
url: /ru/cpp/remove-watermarks/
description: "Удалить только артефакты пагинации водяного знака с первой страницы PDF, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить артефакты пагинации водяного знака PDF в C++"
Abstract: "Отфильтровать артефакты первой страницы по типу Pagination и подтипу Watermark, затем удалить подходящие записи. Водяные знаки, представленные обычным текстом, изображениями или аннотациями, остаются в документе."
---

Пример удаляет только артефакты с типом Pagination и подтипом Watermark на первой странице. Видимые водяные знаки, сохранённые как обычный текст страницы, изображения или аннотации, остаются в PDF. Он не сканирует и не изменяет артефакты на других страницах.

Входной PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь вывода с правом записи для примеров, сохраняющих PDF.

## Удаление артефактов водяного знака

Проверьте как Type, так и Subtype перед удалением каждого соответствующего артефакта первой страницы. Обратная итерация предотвращает пропуск записей после удаления.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите коллекцию первой страницы [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Итерируйтесь назад от [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) до индекса 1.
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) на наличие Pagination и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) на наличие Watermark.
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


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Связанные темы артефактов

- [Добавить водяные знаки](/pdf/ru/cpp/add-watermarks/)
- [Извлечь детали водяных знаков](/pdf/ru/cpp/extract-watermarks/)
- [Работать с PDF артефактами](/pdf/ru/cpp/artifacts/)
