---
title: "Добавление текстовых штампов в PDF на C++"
linktitle: "Текстовые штампы"
type: docs
weight: 110
url: /ru/cpp/text-stamps-in-the-pdf-file/
description: "Добавьте текстовый штамп на страницу PDF и настройте его шрифт, цвет, позицию и поворот с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Позиционирование, поворот и стиль PDF текстовых штампов на C++"
Abstract: "Изучите, как добавить TextStamp на страницу PDF с помощью Aspose.PDF for C++. Настройте шрифт, цвет, позицию, режим фона и поворот штампа перед сохранением."
---

Добавьте текстовый штамп на страницу PDF и настройте его шрифт, цвет, позицию и поворот с помощью Aspose.PDF for C++.

## Добавление текстового штампа с оформлением

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) с образцом штампа.
1. Установите режим фона, позицию и поворот на 90 градусов.
1. Используйте [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) для выбора шрифта Arial и настройки состояния текста печати.
1. Вызовите [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) на странице 1.
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
