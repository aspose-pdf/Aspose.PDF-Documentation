---
title: "Создание поля флажка (CheckBox) на C++"
linktitle: "Создание поля флажка (CheckBox)"
type: docs
weight: 10
url: /ru/cpp/create-checkbox-field/
description: "Создать поле флажка (CheckBox) в C++ с использованием фасада FormEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать поле флажка (CheckBox) с использованием фасада FormEditor"
Abstract: "Добавить флажок1 на страницу 1 с указанием его имени, надписи и прямоугольника."
---

Для выполнения этой задачи используйте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Создание поля флажка

Добавить флажок1 на страницу 1 с указанием его имени, надписи и прямоугольника.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создайте поля с использованием [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/).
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
