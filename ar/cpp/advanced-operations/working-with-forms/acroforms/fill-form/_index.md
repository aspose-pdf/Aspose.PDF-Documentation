---
title: ملء حقول نموذج PDF في C\u002B\u002B
linktitle: ملء AcroForm
type: docs
weight: 20
url: /ar/cpp/fill-form/
description: ملء الحقول المسماة المحددة في نموذج PDF موجود باستخدام Aspose.PDF for C\u002B\u002B.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: ملء حقول AcroForm المسماة باستخدام C\u002B\u002B
Abstract: تعرف على كيفية مطابقة أسماء الحقول الموجودة وتعيين القيم باستخدام واجهة Form في Aspose.PDF for C\u002B\u002B. يملأ المثال أربعة حقول مختارة ويحفظ ملف PDF المحدث.
---

## ملء الحقول المسماة المحددة

يتم تعبئة أسماء الحقول المطابقة فقط. العينة لا تفحص النتيجة المنطقية لـ FillField().

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. جهّز الأسماء والقيم المقدمة للحقول First Name، Last Name، City، و Country.
1. مرّ على FieldNames ومطابقة الأسماء الأربعة المستهدفة.
1. استدعِ [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) للحقول المطابقة.
1. احفظ الواجهة إلى outputFile وأغلقها.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
