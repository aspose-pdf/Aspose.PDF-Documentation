---
title: "Добавление артефактов заголовка и нижнего колонтитула PDF в C++"
linktitle: "Добавление колонтитулов"
type: docs
weight: 70
url: /ru/cpp/artifacts-header-footer/
description: "Добавьте стилизованные артефакты заголовка и нижнего колонтитула на первую страницу PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить центрированный текст заголовка и нижнего колонтитула PDF на страницу в C++"
Abstract: "Используйте HeaderArtifact и FooterArtifact для добавления центрированного текста на страницу 1. В обоих примерах используется шрифт Arial размером 14 пунктов и темно-синий цвет текста."
---

Используйте `HeaderArtifact` и `FooterArtifact` для добавления бегущего текста в виде артефактов страниц. В каждом примере изменяется только первая страница, и требуется наличие шрифта Arial.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Добавление артефакта заголовка

Добавить центрированный текст «Образец заголовка» на первую страницу.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) и установить его текст.
1. Настройте его [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) с шрифтом Arial, размером 14 и цветом текста темно-синим.
1. Установите горизонтальное выравнивание для [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) по центру.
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

Добавьте выровненный по центру текст «Sample Footer» на первую страницу.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) и установить его текст.
1. Настройте его [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) с шрифтом Arial, размером 14 и цветом текста темно-синим.
1. Установите горизонтальное выравнивание для [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) по центру.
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

## Перемещены руководства по инспекции и удалению

<a id="delete-header-and-footer-artifacts"></a>

См. [Удалить заголовки и подвалы](/pdf/ru/cpp/remove-headers-footers/) по этому действию.

## Смежные темы артефактов

- [Удалить заголовки и подвалы](/pdf/ru/cpp/remove-headers-footers/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
