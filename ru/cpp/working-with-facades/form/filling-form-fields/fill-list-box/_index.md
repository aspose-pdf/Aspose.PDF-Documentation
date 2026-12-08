---
title: "Заполнение поля списка на C++"
linktitle: "Заполнение поля списка"
type: docs
weight: 40
url: /ru/cpp/fill-list-box/
description: "Заполнить List Box в C++ с фасадом Form в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Заполнить List Box с фасадом Form"
Abstract: "Установить favorite_colors в Red."
---

Использовать [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Заполнение полей list box

Установить favorite_colors в Red.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Заполните именованные поля с помощью [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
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

void FillListBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"favorite_colors", String(u"Red"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
