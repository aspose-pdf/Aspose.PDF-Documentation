---
title: إعادة تسمية حقول النموذج في C++
linktitle: إعادة تسمية حقول النموذج
type: docs
weight: 30
url: /ar/cpp/rename-form-fields/
description: إعادة تسمية حقول النموذج في C++ باستخدام واجهة Form في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إعادة تسمية حقول النموذج باستخدام واجهة Form
Abstract: إعادة تسمية الاسم الأول والاسم الأخير إلى NewFirstName و NewLastName.
---

استخدام [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## إعادة تسمية حقول النموذج

إعادة تسمية الاسم الأول والاسم الأخير إلى NewFirstName و NewLastName.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. إعادة تسمية الحقل باستخدام [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/).
1. احفظ ملف PDF الناتج باستخدام [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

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
