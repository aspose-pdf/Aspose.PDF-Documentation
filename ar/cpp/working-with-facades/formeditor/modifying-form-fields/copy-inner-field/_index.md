---
title: نسخ الحقل الداخلي في C++
linktitle: نسخ الحقل الداخلي
type: docs
weight: 20
url: /ar/cpp/copy-inner-field/
description: نسخ الحقل الداخلي في C++ باستخدام واجهة FormEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: نسخ الحقل الداخلي باستخدام واجهة FormEditor
Abstract: نسخ الاسم الأول إلى نسخة الاسم الأول في الصفحة 2 عند الإحداثيات المحددة.
---

استخدام [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## نسخ الحقل الداخلي

نسخ الاسم الأول إلى نسخة الاسم الأول في الصفحة 2 عند الإحداثيات المحددة.

1. أنشئ [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. انسخ الحقل داخل المستند باستخدام [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/).
1. احفظ ملف PDF الناتج باستخدام [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
