---
title: "Добавление артефактов заголовка и нижнего колонтитула PDF в C++"
linktitle: "Добавление заголовков и нижних колонтитулов"
type: docs
weight: 70
url: /ru/cpp/artifacts-header-footer/
description: "Добавить стилизованные артефакты заголовка и нижнего колонтитула на первую страницу PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить центрированный текст заголовка и нижнего колонтитула PDF в C++"
Abstract: "Использовать HeaderArtifact и FooterArtifact для добавления центрированного текста на страницу 1. Оба примера используют шрифт Arial 14 пунктов и темно‑синий текст."
---

Использовать `HeaderArtifact` и `FooterArtifact` для добавления бегущего текста в виде артефактов страницы. Каждый пример изменяет только первую страницу и требует наличия шрифта Arial.

Входной PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь вывода с правом записи для примеров, сохраняющих PDF.

## Добавление артефакта заголовка

Добавить центрированный текст Sample Header на первую страницу.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) и установить его текст.
1. Настройте его [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) с шрифтом Arial, размер 14 и темно-синий текст.
1. Установите горизонтальное выравнивание [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) по центру.
1. Добавьте артефакт на первую страницу с помощью [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Добавление артефакта нижнего колонтитула

Добавить центрированный текст Sample Footer на первую страницу.

1. Откройте входные данные PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) и установить его текст.
1. Настройте его [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) с шрифтом Arial, размером 14 и темно-синим текстом.
1. Установите горизонтальное выравнивание [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) по центру.
1. Добавьте артефакт на первую страницу с помощью [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Перемещённые руководства по осмотру и удалению

<a id="delete-header-and-footer-artifacts"></a>

См. [Удалить заголовки и колонтитулы](/pdf/ru/cpp/remove-headers-footers/) для этой операции.

## Связанные темы артефактов

- [Удалить заголовки и колонтитулы](/pdf/ru/cpp/remove-headers-footers/)
- [Работайте с артефактами PDF](/pdf/ru/cpp/artifacts/)
