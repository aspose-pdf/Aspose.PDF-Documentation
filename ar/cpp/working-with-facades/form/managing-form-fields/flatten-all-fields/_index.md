---
title: تسوية جميع الحقول في C++
linktitle: تسوية جميع الحقول
type: docs
weight: 10
url: /ar/cpp/flatten-all-fields/
description: تسوية جميع الحقول في C++ مع واجهة Form في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تسوية جميع الحقول مع واجهة Form
Abstract: تسوية جميع حقول النموذج في محتوى الصفحة قبل حفظ PDF.
---

استخدام [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تسوية جميع الحقول

تسوية جميع حقول النموذج في محتوى الصفحة قبل حفظ PDF.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. سطّح الحقول باستخدام [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/).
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

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
