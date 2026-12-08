---
title: "Добавление нумерации Бэйтса к PDF в C++"
linktitle: "Добавление нумерации Бэйтса"
type: docs
weight: 10
url: /ru/cpp/add-bates-numbering/
description: "Применить шестизначную нумерацию Бэйтса через прямые или пагинационные API с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Применить последовательные идентификаторы Бэйтса к страницам PDF в C++"
Abstract: "Настроить общий BatesNArtifact и применить его с помощью AddBatesNumbering или AddPagination. Оба предоставленных примера на C++ добавляют две пустые страницы перед нумерацией всех страниц документа."
---

Нумерация Бэйтса назначает последовательные идентификаторы страницам. Оба примера добавления на C++ добавляют две пустые страницы к входному документу перед нумерацией всей коллекции страниц. Это поведение отличается от примеров на Python, которые нумеруют существующие страницы.

Общий вспомогательный модуль задает шесть цифр, начиная с `000001`, без префикса и суффикса, с расположением внизу справа. Сохраните его как `bates-artifact.h` рядом с любым примером добавления. Настройте SDK и выберите путь для записи вывода.

## Настройка общего артефакта Bates

Сохраните следующий вспомогательный файл как bates-artifact.h рядом с примерами добавления. Он настраивает шесть цифр, начиная с 1, все страницы до конца документа, без префикса и суффикса, выравнивание снизу‑справа и явные отступы.

1. Создайте [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Установите её диапазон страниц и подмножество, используя свойства [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Установите количество цифр, начальное число, префикс и суффикс в [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Настройте выравнивание и отступы через свойства [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## Добавление нумерации Bates напрямую

Добавьте две пустые страницы и примените общий артефакт Bates к страницам документа.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте две страницы с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Вызовите CreateBatesArtifact() для получения настроенного [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Примените его с [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## Добавление нумерации Bates через пагинацию

Используйте тот же вспомогательный метод, но передайте артефакт Bates в коллекцию объектов PaginationArtifact в AddPagination().

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте две страницы с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Вызовите CreateBatesArtifact() и добавить результат в список объектов [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Вызовите [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) для коллекции страниц документа.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## Перемещённые руководства по инспекции и удалению

<a id="delete-bates-numbering"></a>

См. [Удалить нумерацию Бейтса.](/pdf/ru/cpp/remove-bates-numbering/) для этой операции.

## Связанные темы артефактов

- [Удалить нумерацию Бейтса](/pdf/ru/cpp/remove-bates-numbering/)
- [Работать с PDF артефактами](/pdf/ru/cpp/artifacts/)
