---
title: "Получение значений полей на C++"
linktitle: "Получение значений полей"
type: docs
weight: 50
url: /ru/cpp/get-field-values/
description: "Получение значений полей на C++ с использованием фасада формы в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Получение значений полей с использованием фасада формы"
Abstract: "Перебор имен полей и вывод текущего значения каждого поля."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Анализ полей формы

Перебор имен полей и вывод текущего значения каждого поля.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Считайте имена полей с помощью [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Считайте значение каждого поля с помощью [Form::GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/getfield/).
1. Выведите результаты или диагностические сообщения, показанные в примере.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void InspectFormFields(String inputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);

    for (auto fieldName : form->get_FieldNames())
    {
        std::cout << fieldName << " = " << form->GetField(fieldName) << std::endl;
    }
}
} // namespace Facades::Examples::PDF_Form
```
