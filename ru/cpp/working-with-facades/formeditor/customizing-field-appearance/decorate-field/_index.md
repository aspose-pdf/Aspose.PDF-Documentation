---
title: "Оформить поле в C++"
linktitle: "Оформить поле"
type: docs
weight: 10
url: /ru/cpp/decorate-field/
description: "Оформить поле в C++ с фасадом FormEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Оформить поле с фасадом FormEditor"
Abstract: "Применить красный фон, синий текст, зеленую рамку и центрировать выравнивание к First Name."
---

Использовать [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Оформить поле

Применить красный фон, синий текст, зеленую рамку и центрировать выравнивание к First Name.

1. Настройте цвета поля и выравнивание с помощью [FormFieldFacade](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formfieldfacade/).
1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите фасад через [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/), используя примерные значения.
1. Примените настроенный внешний вид с [FormEditor::DecorateField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/decoratefield/).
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
