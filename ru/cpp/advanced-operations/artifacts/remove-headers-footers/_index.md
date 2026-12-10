---
title: "Удаление артефактов заголовка и нижнего колонтитула PDF в C++"
linktitle: "Удаление заголовков и подвалов"
type: docs
weight: 110
url: /ru/cpp/remove-headers-footers/
description: "Удалить артефакты разметки страницы (нумерации) в виде заголовка и нижнего колонтитула с первой страницы PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удаление артефактов нумерации страниц (шапки и подвала) в PDF с помощью C++"
Abstract: "Удалить артефакты первой страницы, классифицированные как «Разметка страницы (нумерация)» с подтипом «Заголовок» или «Нижний колонтитул». В данном примере сохраняются прочие классификации артефактов и обычное содержимое страницы."
---

В примере обрабатывается только страница 1 и удаляются артефакты разметки страницы с подтипами «Заголовок» или «Нижний колонтитул». Текст, изображения или аннотации, которые просто выглядят как заголовок или нижний колонтитул, данным фильтром не отбираются.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Удаление артефактов заголовка и нижнего колонтитула

Удалить артефакты разметки страницы (нумерации) в виде заголовка и нижнего колонтитула с первой страницы. Прочие типы и подтипы артефактов остаются в коллекции.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите коллекцию [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) для первой страницы.
1. Итеративно выполняйте движение назад от [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) до индекса 1.
1. Проверьте [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) на предмет постраничной нумерации и [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) на предмет заголовков или нижних колонтитулов.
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

## Смежные темы артефактов

- [Добавление колонтитулов](/pdf/ru/cpp/artifacts-header-footer/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
