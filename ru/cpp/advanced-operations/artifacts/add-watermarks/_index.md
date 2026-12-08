---
title: "Добавление артефактов водяных знаков PDF в C++"
linktitle: "Добавление водяных знаков"
type: docs
weight: 30
url: /ru/cpp/add-watermarks/
description: "Добавить артефакт стилизованного текстового водяного знака на первую страницу PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Поместить артефакт стилизованного текстового водяного знака в C\\u002B\\u002B"
Abstract: "Создать центрированный WatermarkArtifact с жирным текстом Arial, поворотом на 60 градусов и непрозрачностью 0.2. Пример на C\\u002B\\u002B размещает его позади содержимого первой страницы."
---

Использовать `WatermarkArtifact` для добавления текстового водяного знака на страницу 1. В примере используется Arial, поэтому сделайте этот шрифт доступным для приложения.

Входной PDF должен содержать как минимум одну страницу. Настройте SDK Aspose.PDF for C++ и используйте путь для вывода, доступный для записи, в примерах, сохраняющих PDF.

## Добавление текстового водяного знак

Создать центрированный WATERMARK полужирным шрифтом Arial 72 пункта с цветом BlueViolet, поворот 60 градусов и непрозрачность 0.2. IsBackground размещает его за содержимым страницы.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Настройте [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) с шрифтом Arial, размером, цветом и полужирным стилем.
1. Создайте [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) и установить его текст и состояние с [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. Установите горизонтальное и вертикальное выравнивание для [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Установите поворот, непрозрачность и IsBackground для [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Добавьте артефакт на первую страницу с [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Перемещённые руководства по инспекции и удалению

<a id="read-watermark-text-and-bounds"></a>

Смотрите [Извлечь детали водяного знака](/pdf/ru/cpp/extract-watermarks/) для этой операции.

<a id="delete-watermark-artifacts"></a>

Смотрите [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/) для этой операции.

## Связанные темы артефактов

- [Извлечь детали водяного знака](/pdf/ru/cpp/extract-watermarks/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Работайте с PDF артефактами](/pdf/ru/cpp/artifacts/)
