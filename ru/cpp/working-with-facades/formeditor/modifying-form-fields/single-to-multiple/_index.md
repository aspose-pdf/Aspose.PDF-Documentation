---
title: "Преобразовать односторочное поле в многострочное в C++"
linktitle: "Поле одиночной строки в поле многострочного ввода"
type: docs
weight: 80
url: /ru/cpp/single-to-multiple/
description: "Преобразовать односторочное поле в многострочное в C++ с использованием фасада FormEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Преобразовать односторочное поле в многострочное с использованием фасада FormEditor"
Abstract: "Преобразовать поле City из односторочного в многострочное."
---

Для выполнения этой задачи используйте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Преобразование одного в несколько

Преобразовать поле City из односторочного в многострочное.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Включение многострочного ввода с помощью [FormEditor::Single2Multiple()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/single2multiple/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SingleToMultiple(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->Single2Multiple(u"City");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
