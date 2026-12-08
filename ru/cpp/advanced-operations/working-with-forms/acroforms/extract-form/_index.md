---
title: "Извлечение данных формы PDF в C++"
linktitle: "Извлечение AcroForm"
type: docs
weight: 30
url: /ru/cpp/extract-form/
description: "Прочитать значения полей формы PDF и экспортировать объект JSON с парами имя‑значение, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прочитать значения AcroForm и экспортировать данные полей в JSON в C++"
Abstract: "Узнайте, как перечислять имена полей и получать их значения через фасад Form в Aspose.PDF for C++. Пример JSON экранирует строки, тогда как второй пункт входа делегирует ту же реализацию."
---

Прочитать значения полей формы PDF и экспортировать объект JSON с парами имя‑значение, используя Aspose.PDF for C++.

## Вывод имён полей и их значения

Параметр outputFile не используется; результаты выводятся в консоль.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входного PDF.
1. Итерируйте по FieldNames.
1. Вызовите [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) на [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для каждого имени и выведите значение.
1. Выведите количество полей и закройте фасад.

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

Это экспортирует имена и значения, а не полные определения полей, геометрию виджетов или настройки внешнего вида.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входного PDF.
1. Определите вспомогательную функцию, которая экранирует кавычки, обратные слеши и управляющие символы.
1. Пройдитесь по FieldNames и получите каждое значение с помощью [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) на [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Создайте объект JSON, свойства которого сопоставляют имена полей со строковыми значениями.
1. Запишите текст JSON в outputFile и закройте фасад.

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

## Использование делегирующей точки входа JSON

Несмотря на суффикс Doc, эта обертка не использует отдельный API сериализации JSON на основе Document.

1. Сохраните объявление и реализацию ExtractFormFieldsToJson() доступными.
1. Вызовите ExtractFormFieldsToJsonDoc() с входным PDF и путями к выходному JSON.
1. Позвольте ему делегировать предшествующему экспортеру JSON.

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
