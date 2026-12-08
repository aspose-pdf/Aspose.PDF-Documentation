---
title: "Добавление резинового штампа в C++"
linktitle: "Добавление резинового штампа"
type: docs
weight: 10
url: /ru/cpp/add-rubber-stamp/
description: "Добавить резиновый штамп в C++ с помощью PdfContentEditor фасада в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить резиновый штамп с помощью PdfContentEditor фасада"
Abstract: "Создать зеленый штамп «Утверждено» в виде аннотации на странице 1."
---

Использовать [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Добавление резиновой печати

Создать зеленый штамп «Утверждено» в виде аннотации на странице 1.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создайте аннотацию резиновой печати с [PdfContentEditor::CreateRubberStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createrubberstamp/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/color.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;
using DrawingColor = System::Drawing::Color;

void AddRubberStamp(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateRubberStamp(1, Rectangle(120, 450, 180, 60), u"Approved", u"Approved by reviewer",
                              DrawingColor::get_Green());
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
