---
title: "Заполнение полей формы PDF на C++"
linktitle: "Заполнение AcroForm"
type: docs
weight: 20
url: /ru/cpp/fill-form/
description: "Заполните выбранные именованные поля в существующей форме PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Заполнение именованных полей AcroForm с использованием C++"
Abstract: "Узнайте, как сопоставлять существующие имена полей и присваивать значения с помощью фасада Form в Aspose.PDF for C++. Пример заполняет четыре выбранных поля и сохраняет обновлённый PDF."
---

## Заполнение выбранных именованных полей

Заполняются только поля с совпадающими именами. В образце не проверяется логический результат метода FillField().

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Подготовка указанных имён и значений для поля «Имя», «Фамилия», «Город» и «Страна».
1. Перебор FieldNames и сопоставление четырёх целевых имён.
1. Вызов [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для полей с совпадающими именами.
1. Сохраните фасад в outputFile и закрыть его.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
