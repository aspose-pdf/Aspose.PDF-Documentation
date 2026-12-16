---
title: "Добавление нумерации Бейтса в PDF на C++"
linktitle: "Добавление нумерации Бейтса"
type: docs
weight: 10
url: /ru/cpp/add-bates-numbering/
description: "Применение шестизначной нумерации Бейтса с помощью прямых или API нумерации страниц с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Применить последовательные бейтс-идентификаторы к PDF-страницам на C++"
Abstract: "Настроить общий артефакт BatesNArtifact и применить его с помощью AddBatesNumbering или AddPagination. Оба приведенных примера на C++ добавляют две пустые страницы перед пронумерованием всех страниц документа."
---

Нумерация по Бейтсу присваивает последовательные идентификаторы страницам. Оба примера дополнения на C++ добавляют две пустые страницы к входному документу перед нумерацией всей совокупности страниц. Это поведение отличается от поведения в примерах на Python, которые нумеруют существующие страницы.

Общий вспомогательный модуль задает шесть цифр, начиная с `000001`, без префикса и суффикса, и размещение в правом нижнем углу. Сохраните его как `bates-artifact.h` рядом с одним из примеров дополнения. Настройте SDK и выберите путь к выходному файлу, доступному для записи.

## Настройка общего артефакта Бейтса

Сохраните следующий вспомогательный модуль как bates-artifact.h рядом с примерами дополнения. Он настраивает шесть цифр, начиная с 1, для всех страниц до конца документа, без префикса и суффикса, с выравниванием в правом нижнем углу и явно заданными отступами.

1. Создайте [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Установите диапазон страниц и подмножество с помощью свойств [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Установите количество цифр, начальный номер, префикс и суффикс в [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Настройте выравнивание и поля с помощью свойств [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).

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

## Добавление нумерации Бейтса непосредственно

Добавить две пустые страницы и применить общий артефакт нумерации Бейтса к страницам документа.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте две страницы с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Вызовите CreateBatesArtifact() для получения настроенного [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Примените его с помощью [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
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

## Добавление номеров Бейтса через нумерацию страниц

Использование того же вспомогательного объекта, но передача артефакта Бейтса в коллекции объектов PaginationArtifact методу AddPagination().

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте две страницы с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Вызовите CreateBatesArtifact() и добавьте результат в список объектов [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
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

## Перемещены руководства по инспекции и удалению

<a id="delete-bates-numbering"></a>

См. [Удалить нумерацию Бейтса](/pdf/ru/cpp/remove-bates-numbering/) по этому действию.

## Смежные темы артефактов

- [Удалить нумерацию Бейтса](/pdf/ru/cpp/remove-bates-numbering/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
