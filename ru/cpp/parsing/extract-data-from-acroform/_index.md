---
title: "Извлечение данных AcroForm на C++"
linktitle: "Извлечение данных из AcroForm"
type: docs
weight: 50
url: /ru/cpp/extract-data-from-acroform/
description: "Считайте поля формы PDF и экспортируйте значения в XML, FDF, XFDF или файл в формате JSON с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Считывание и экспортирование значений полей формы PDF на C++"
Abstract: "Изучите, как считывать имена и значения полей AcroForm с помощью Aspose.PDF for C++. Примеры экспортируют данные формы в XML, FDF и XFDF, а также записывают значения полей в файл в формате JSON."
---

Считайте поля формы PDF и экспортируйте значения в XML, FDF, XFDF или файл в формате JSON с помощью Aspose.PDF for C++.

## Считывание имен и значений полей

Выведите частичное имя и значение каждого поля формы.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите поля формы документа.
1. Проходите по полям и считывайте PartialName и Value.
1. Выведите каждый идентификатор и значение.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## Экспорт данных формы в XML

Запишите данные формы в поток вывода XML.

1. Создайте фасад [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) из входного файла.
1. Откройте поток вывода для записи.
1. Вызовите [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Закройте поток вывода.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Экспорт данных формы в FDF

Запишите данные формы в поток вывода FDF.

1. Создайте фасад [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) из входного файла.
1. Откройте поток вывода для записи.
1. Вызовите [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Закройте поток вывода.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Экспорт данных формы в XFDF

Запишите данные формы в поток вывода XFDF.

1. Создайте фасад [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) из входного файла.
1. Откройте поток вывода для записи.
1. Вызовите [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Закройте поток вывода.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Экспорт значений полей в файл в стиле JSON

Создайте объект, отображающий имена полей на их значения, и запишите его рядом с входным PDF.

Помощник только экранирует обратные слеши и кавычки. Значения, содержащие управляющие символы, такие как переводы строк, требуют дополнительного экранирования JSON. Пример перезаписывает полученный путь JSON-выхода.

1. Создайте фасад [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) из входного файла.
1. Прочитайте FieldNames и получите каждое значение с помощью [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Используйте предоставленный помощник для экранирования обратных слешей и кавычек.
1. Создайте текст объекта с помощью StringBuilder.
1. Сохраните текст в inputFile + .json.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
