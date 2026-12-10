---
title: "Экспорт в FDF на C++"
linktitle: "Экспорт в FDF"
type: docs
weight: 10
url: /ru/cpp/export-to-fdf/
description: "Экспорт в FDF на C++ с использованием фасада Form в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт в FDF с использованием фасада Form"
Abstract: "Экспорт связанных данных формы в поток вывода FDF."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Экспорт FDF

Экспорт связанных данных формы в поток вывода FDF.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Запишите данные FDF с использованием [Form::ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportfdf/).
1. Использование выходного потока в качестве экспортируемого файла данных.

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

void ExportFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportFdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
