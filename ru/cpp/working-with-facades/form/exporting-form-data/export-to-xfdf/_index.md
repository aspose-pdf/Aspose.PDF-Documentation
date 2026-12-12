---
title: "Экспорт в XFDF на C++"
linktitle: "Экспорт в XFDF"
type: docs
weight: 20
url: /ru/cpp/export-to-xfdf/
description: "Экспорт в XFDF на C++ с использованием фасада Form в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт в XFDF с использованием фасада Form"
Abstract: "Экспорт связанных данных формы в поток вывода XFDF."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Экспорт XFDF

Экспорт связанных данных формы в поток вывода XFDF.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Запишите данные XFDF с использованием [Form::ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxfdf/).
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

void ExportXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXfdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
