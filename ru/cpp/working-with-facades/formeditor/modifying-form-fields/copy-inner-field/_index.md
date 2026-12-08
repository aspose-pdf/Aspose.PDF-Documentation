---
title: "Копировать внутреннее поле в C++"
linktitle: "Копировать внутреннее поле"
type: docs
weight: 20
url: /ru/cpp/copy-inner-field/
description: "Копировать внутреннее поле в C++ с фасадом FormEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Копировать внутреннее поле с фасадом FormEditor"
Abstract: "Скопировать First Name в First Name Copy на странице 2 по указанным координатам."
---

Использовать [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Копировать внутреннее поле

Скопировать First Name в First Name Copy на странице 2 по указанным координатам.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Скопируйте поле внутри документа с [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
