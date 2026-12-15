---
title: "Заполнение полей флажков на C++"
linktitle: "Заполнение полей флажков"
type: docs
weight: 20
url: /ru/cpp/fill-check-box-fields/
description: "Заполнение полей флажков в C++ с помощью фасада формы в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Заполнение полей флажков с помощью фасада формы"
Abstract: "Установите subscribe_newsletter и accept_terms в экспортное значение Да."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Заполнение полей с флажками

Установите subscribe_newsletter и accept_terms в экспортное значение Да.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Заполните именованные поля значением [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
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

void FillCheckBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"subscribe_newsletter", String(u"Yes"));
    form->FillField(u"accept_terms", String(u"Yes"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
