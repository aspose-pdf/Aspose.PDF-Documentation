---
title: "Преобразовать все поля в C++"
linktitle: "Упростить все поля"
type: docs
weight: 10
url: /ru/cpp/flatten-all-fields/
description: "Преобразовать все поля в C++ с использованием фасада Form в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Преобразовать все поля с использованием фасада Form"
Abstract: "Преобразовать все поля формы в содержимое страницы перед сохранением PDF."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Сплоскить все поля

Преобразовать все поля формы в содержимое страницы перед сохранением PDF.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Сплоскить поля с [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/).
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
