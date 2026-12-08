---
title: "Создание поля CheckBox в C++"
linktitle: "Создание поля CheckBox"
type: docs
weight: 10
url: /ru/cpp/create-checkbox-field/
description: "Создать поле CheckBox в C++ с фасадом FormEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать поле CheckBox с фасадом FormEditor"
Abstract: "Добавить checkbox1 на страницу 1 с его именем, подписью и прямоугольником."
---

Использовать [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Создание поля check box

Добавить checkbox1 на страницу 1 с его именем, подписью и прямоугольником.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создайте поля с [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateCheckBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::CheckBox, u"checkbox1", u"Check Box 1", 1, 240, 498, 256, 514);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
