---
title: "Установка выравнивания поля в C++"
linktitle: "Установка выравнивания поля"
type: docs
weight: 30
url: /ru/cpp/set-field-alignment/
description: "Установить выравнивание поля в C++ с фасадом FormEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установить выравнивание поля с фасадом FormEditor"
Abstract: "Центрировать текст в First Name."
---

Использовать [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Установка выравнивания поля

Центрировать текст в First Name.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите выравнивание поля с [FormEditor::SetFieldAlignment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldalignment/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldAlignment(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetFieldAlignment(u"First Name", FormFieldFacade::AlignCenter);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
