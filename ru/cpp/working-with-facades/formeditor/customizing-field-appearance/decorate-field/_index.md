---
title: "Оформление поля на C++"
linktitle: "Оформление поля"
type: docs
weight: 10
url: /ru/cpp/decorate-field/
description: "Оформление поля на C++ с помощью фасада FormEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Оформление поля с помощью фасада FormEditor"
Abstract: "Применить красный фон, синий текст, зелёную рамку и выравнивание по центру к полю «Имя»."
---

Для выполнения этой задачи используйте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Оформление поля

Применить красный фон, синий текст, зелёную рамку и выравнивание по центру к полю «Имя».

1. Настройка цветов и выравнивания поля с помощью [FormFieldFacade](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formfieldfacade/).
1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установка фасада через [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) с использованием примерных значений.
1. Применение настроенного внешнего вида с помощью [FormEditor::DecorateField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/decoratefield/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using DrawingColor = System::Drawing::Color;

void DecorateField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    auto facade = MakeObject<FormFieldFacade>();
    facade->set_BackgroundColor(DrawingColor::get_Red());
    facade->set_TextColor(DrawingColor::get_Blue());
    facade->set_BorderColor(DrawingColor::get_Green());
    facade->set_Alignment(FormFieldFacade::AlignCenter);
    editor->set_Facade(facade);
    editor->DecorateField(u"First Name");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
