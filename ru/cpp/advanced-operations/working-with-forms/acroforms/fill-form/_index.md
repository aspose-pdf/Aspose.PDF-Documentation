---
title: "Заполнение полей формы PDF в C++"
linktitle: "Заполнение AcroForm"
type: docs
weight: 20
url: /ru/cpp/fill-form/
description: "Заполнить выбранные именованные поля в существующей форме PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Заполнить именованные поля AcroForm при помощи C\\u002B\\u002B"
Abstract: "Узнайте, как сопоставлять существующие имена полей и присваивать значения с помощью фасада Form в Aspose.PDF for C++. Пример заполняет четыре выбранных поля и сохраняет обновлённый PDF."
---

## Заполнение выбранных именованных полей

Заполняются только совпадающие имена полей. Пример не проверяет логический результат FillField().

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Подготовить предоставленные имена и значения для имени, фамилии, города и страны.
1. Перебрать FieldNames и сопоставить четыре целевых имени.
1. Вызовите [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) на [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для сопоставления полей.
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
