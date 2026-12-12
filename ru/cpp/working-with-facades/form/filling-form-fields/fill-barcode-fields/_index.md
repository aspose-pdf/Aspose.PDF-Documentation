---
title: "Заполнение полей штрих-кода на C++"
linktitle: "Заполнение полей штрих-кода"
type: docs
weight: 50
url: /ru/cpp/fill-barcode-fields/
description: "Заполнение полей штрих-кода на C++ с помощью фасада Form в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Заполнение полей штрих-кода с помощью фасада формы"
Abstract: "Установить product_barcode в значение 123456789012."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Заполнение полей штрих-кода

Установить product_barcode в значение 123456789012.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установка значения поля штрих-кода с помощью [Form::FillBarcodeField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillbarcodefield/).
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

void FillBarcodeFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillBarcodeField(u"product_barcode", u"123456789012");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
