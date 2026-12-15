---
title: "Извлечение данных из формы PDF на C++"
linktitle: "Извлечение данных формы"
type: docs
weight: 30
url: /ru/cpp/extract-form/
description: "Считать значения поля формы PDF и экспортировать объект JSON «имя-значение», используя Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Считать значения AcroForm и экспортировать данные полей в JSON в C++"
Abstract: "Узнайте, как перечислять имена полей и получать значения через фасад Form в Aspose.PDF for C++. Пример JSON экранирует строки, а второй точка входа делегирует ту же реализацию."
---

Считать значения поля формы PDF и экспортировать объект JSON «имя-значение», используя Aspose.PDF for C++.

## Печать имен и значений полей

Параметр outputFile не используется; результаты выводятся в консоль.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Переберите FieldNames.
1. Вызовите [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) по каждому имени и напечатайте значение.
1. Напечатайте количество полей и закройте фасад.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## Экспорт значений полей в формате JSON

Экспортируются только имена и значения, а не полные определения полей, геометрия виджетов или настройки отображения.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Определите вспомогательную функцию, экранирующую кавычки, обратные слэши и управляющие символы.
1. Переберите имена полей (FieldNames) и извлеките каждое значение с помощью [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) из [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Сгенерируйте объект JSON, свойства которого сопоставляются именам полей и строковым значениям.
1. Запишите текст JSON в outputFile и закрытие фасада.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## Использование точки входа JSON с делегированием

Несмотря на суффикс Doc, данный обработчик не использует отдельный API сериализации JSON на основе документа.

1. Сохраните объявление и реализацию функции ExtractFormFieldsToJson().
1. Вызовите ExtractFormFieldsToJsonDoc() с входными данными PDF и путями вывода JSON.
1. Пусть она делегирует предыдущему экспортеру JSON.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
