---
title: "Удаление фоновых артефактов из PDF на C++"
linktitle: "Удаление фоновых артефактов"
type: docs
weight: 80
url: /ru/cpp/remove-backgrounds/
description: "Удалить артефакты разрывов страниц и фона с первой PDF-страницы с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить фоновые артефакты разрывов страниц в C++"
Abstract: "Удалить артефакты, классифицируемые как «Разрыв страницы» и «Фон», со страницы 1. Пример выполняет обратный перебор коллекции артефактов перед сохранением документа."
---

Пример обрабатывает только первую страницу и удаляет артефакты, тип которых равен «Разрыв страницы», а подтип — «Фон». Содержимое, похожее на фон и хранимое как обычный текст страницы, изображения или аннотации, не попадает под это фильтрование.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Удаление фоновых артефактов

Удалить артефакты разрывов страниц с подтипом «Фон» со страницы 1. Обратный перебор предотвращает пропуск элементов при сокращении коллекции.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите коллекцию [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) для первой страницы.
1. Итеративно выполняйте движение назад от [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) до индекса 1.
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) на наличие разбиения на страницы и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) на наличие фоновых элементов.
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

## Смежные темы артефактов

- [Добавление фонов](/pdf/ru/cpp/add-backgrounds/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
