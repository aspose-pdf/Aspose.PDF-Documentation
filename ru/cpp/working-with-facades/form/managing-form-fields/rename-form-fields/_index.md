---
title: "Переименование полей формы на C++"
linktitle: "Переименование полей формы"
type: docs
weight: 30
url: /ru/cpp/rename-form-fields/
description: "Переименовать поля формы в C++ с помощью фасада формы в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Переименовать поля формы с помощью фасада формы"
Abstract: "Переименовать «Имя» и «Фамилия» в NewFirstName и NewLastName."
---

Для выполнения этой задачи используйте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Переименование полей формы

Переименовать «Имя» и «Фамилия» в NewFirstName и NewLastName.

1. Создайте [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Переименуйте поле с помощью [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/).
1. Сохраните полученный PDF с помощью [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void RenameFormFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->RenameField(u"First Name", u"NewFirstName");
    form->RenameField(u"Last Name", u"NewLastName");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
