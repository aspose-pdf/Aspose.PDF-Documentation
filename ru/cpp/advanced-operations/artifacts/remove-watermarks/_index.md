---
title: "Удаление артефактов водяных знаков из PDF на C++"
linktitle: "Удаление водяных знаков"
type: docs
weight: 90
url: /ru/cpp/remove-watermarks/
description: "Удалите только артефакты водяного знака с постраничной нумерации на первой странице PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удаление артефактов нумерации страниц (водяных знаков) в PDF с помощью C++"
Abstract: "Отфильтруйте артефакты первой страницы по типу «Постраничная нумерация» и подтипу «Водяной знак», затем удалите соответствующие записи. Водяные знаки, представленные обычным текстом, изображениями или аннотациями, остаются в документе."
---

Пример удаляет только артефакты с типом «Постраничная нумерация» и подтипом «Водяной знак» на первой странице. Видимые водяные знаки, хранящиеся как обычный текст страницы, изображения или аннотации, остаются в PDF. Артефакты на других страницах не сканируются и не изменяются.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Удаление артефактов водяного знака

Проверьте и Тип, и Подтип перед удалением каждого соответствующего артефакта первой страницы. Обратный порядок перебора предотвращает пропуск записей после удаления.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите коллекцию [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) для первой страницы.
1. Итеративно выполняйте движение назад от [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) до индекса 1.
1. См. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) — Пагинация, и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) — Водяной знак.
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

## Смежные темы артефактов

- [Добавление водяных знаков](/pdf/ru/cpp/add-watermarks/)
- [Извлечь сведения о водяном знаке](/pdf/ru/cpp/extract-watermarks/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
