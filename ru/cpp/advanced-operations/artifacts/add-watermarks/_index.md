---
title: "Добавление водяных знаков в PDF в виде артефактов на C++"
linktitle: "Добавление водяных знаков"
type: docs
weight: 30
url: /ru/cpp/add-watermarks/
description: "Добавление артефакта водяного знака в виде стилизованного текста на первую PDF-страницу с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Размещение артефакта водяного знака в виде стилизованного текста в C++"
Abstract: "Создать WatermarkArtifact по центру с полужирным шрифтом Arial, поворотом 60 градусов и непрозрачностью 0,2. В примере на C++ он размещается за содержимым первой страницы."
---

Используйте `WatermarkArtifact` для добавления текстовой водяной метки на страницу 1. В примере используется Arial, поэтому обеспечьте доступность этого шрифта для приложения.

Входной файл PDF должен содержать хотя бы одну страницу. Настройте Aspose.PDF for C++ SDK и используйте путь к выходному файлу, допускающему запись, для примеров, сохраняющих PDF.

## Добавление текстовой водяной метки

Создать WATERMARK по центру полужирным шрифтом Arial размером 72 пункта с текстом BlueViolet, поворотом 60 градусов и непрозрачностью 0,2. Параметр IsBackground размещает её за содержимым страницы.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Настройте [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) с использованием шрифта Arial, размера, цвета и стиля жирного начертания.
1. Создайте [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) и установите его текстовое содержимое и состояние с помощью [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. Установите горизонтальное и вертикальное выравнивание для [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Установите угол поворота, прозрачность и свойство IsBackground для [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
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

## Перемещены руководства по инспекции и удалению

<a id="read-watermark-text-and-bounds"></a>

См. [Извлечь сведения о водяном знаке](/pdf/ru/cpp/extract-watermarks/) по этому действию.

<a id="delete-watermark-artifacts"></a>

См. [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/) по этому действию.

## Смежные темы артефактов

- [Извлечь сведения о водяном знаке](/pdf/ru/cpp/extract-watermarks/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Работа с артефактами PDF](/pdf/ru/cpp/artifacts/)
