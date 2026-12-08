---
title: "Экспорт в XML на C++"
linktitle: "Экспорт в XML"
type: docs
weight: 40
url: /ru/cpp/export-to-xml/
description: "Экспорт в XML на C\\u002B\\u002B с фасадом Form в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт в XML с фасадом Form"
Abstract: "Экспорт привязанных данных формы в поток вывода XML."
---

Использовать [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Экспорт XML

Экспорт привязанных данных формы в поток вывода XML.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Запишите данные XML с помощью [Form::ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxml/).
1. Используйте поток вывода как файл экспортированных данных.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ExportXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXml(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
