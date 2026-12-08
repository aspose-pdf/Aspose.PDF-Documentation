---
title: "Импорт данных XML в C++"
linktitle: "Импорт данных XML"
type: docs
weight: 40
url: /ru/cpp/import-xml-data/
description: "Импортировать данные XML в C++ с фасадом Form в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Импортировать данные XML с фасадом Form"
Abstract: "Прочитать данные XML из dataFile и импортировать их в привязанную форму."
---

Использовать [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Импорт XML

Прочитать данные XML из dataFile и импортировать их в привязанную форму.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Импортируйте данные XML с [Form::ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxml/).
1. Сохраните полученный PDF с помощью [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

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

void ImportXml(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXml(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
