---
title: "Раскройте все поля в C++"
linktitle: "Развернуть все поля"
type: docs
weight: 10
url: /ru/cpp/flatten-all-fields/
description: "Раскройте все поля в C++ с помощью фасада Form в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Раскройте все поля формы с помощью фасада Form"
Abstract: "Раскройте все поля формы в содержимое страницы перед сохранением PDF."
---

Использовать [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Раскройте все поля

Раскройте все поля формы в содержимое страницы перед сохранением PDF.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Раскройте поля с помощью [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/).
1. Сохраните полученный PDF с помощью [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
