---
title: "Создание поля выпадающего списка (ComboBox) на C++"
linktitle: "Создание поля со списком (ComboBox)"
type: docs
weight: 20
url: /ru/cpp/create-combobox-field/
description: "Создать поле выпадающего списка (ComboBox) на C++ с помощью фасада FormEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать поле выпадающего списка (ComboBox) с использованием фасада FormEditor"
Abstract: "Создать combobox1 на странице 1 и добавить варианты выбора «Австралия» и «Новая Зеландия»."
---

Для выполнения этой задачи используйте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Создание поля со списком

Создать combobox1 на странице 1 и добавить варианты выбора «Австралия» и «Новая Зеландия».

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создайте поля с использованием [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/).
1. Добавьте элементы выбора с [FormEditor::AddListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addlistitem/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateComboBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::ComboBox, u"combobox1", u"Australia", 1, 230, 498, 350, 514);
    editor->AddListItem(u"combobox1", MakeArray<String>({u"Australia", u"Australia"}));
    editor->AddListItem(u"combobox1", MakeArray<String>({u"New Zealand", u"New Zealand"}));
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
