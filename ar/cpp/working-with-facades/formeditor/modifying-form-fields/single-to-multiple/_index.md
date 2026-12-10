---
title: تحويل الحقل أحادي السطر إلى حقل متعدد الأسطر في C++
linktitle: تحويل حقل أحادي السطر إلى حقل متعدد الأسطر
type: docs
weight: 80
url: /ar/cpp/single-to-multiple/
description: تحويل الحقل أحادي السطر إلى حقل متعدد الأسطر في C++ باستخدام واجهة FormEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحويل الحقل أحادي السطر إلى حقل متعدد الأسطر باستخدام واجهة FormEditor
Abstract: تحويل City من حقل أحادي السطر إلى حقل متعدد الأسطر.
---

استخدام [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## من أحادي إلى متعدد

تحويل City من حقل أحادي السطر إلى حقل متعدد الأسطر.

1. أنشئ [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. مكّن الإدخال متعدد الأسطر مع [FormEditor::Single2Multiple()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/single2multiple/).
1. احفظ ملف PDF الناتج باستخدام [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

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
