---
title: ملء حقول خانات الاختيار في C++
linktitle: ملء حقول خانات الاختيار
type: docs
weight: 20
url: /ar/cpp/fill-check-box-fields/
description: ملء حقول خانات الاختيار في C++ باستخدام واجهة Form في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: ملء حقول خانات الاختيار باستخدام واجهة Form
Abstract: عيّن subscribe_newsletter و accept_terms إلى قيمة التصدير نعم.
---

استخدام [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## ملء حقول خانات الاختيار

عيّن subscribe_newsletter و accept_terms إلى قيمة التصدير نعم.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. املأ الحقول المسماة بـ [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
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

void FillCheckBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"subscribe_newsletter", String(u"Yes"));
    form->FillField(u"accept_terms", String(u"Yes"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
