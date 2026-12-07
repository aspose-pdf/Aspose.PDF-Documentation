---
title: إضافة طوابع صفحات PDF في C++
linktitle: طوابع الصفحات
type: docs
weight: 130
url: /ar/cpp/page-stamps-in-the-pdf-file/
description: استخدام الصفحة الأولى من ملف PDF آخر كطابع خلفية على الصفحة الأولى من ملف PDF الهدف باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تراكب صفحة PDF المصدر كخلفية في C++
Abstract: تعرّف على كيفية استخدام PdfPageStamp لتراكب الصفحة الأولى من ملف PDF آخر على الصفحة الأولى من المستند الهدف باستخدام Aspose.PDF for C++. يستخدم الطابع وضع الخلفية ويضيف محتوى الصفحة دون إدراج صفحة جديدة.
---

استخدام الصفحة الأولى من ملف PDF آخر كطابع خلفية على الصفحة الأولى من ملف PDF الهدف باستخدام Aspose.PDF for C++.

## إضافة طابع إلى صفحة من PDF آخر

يجب أن يحتوي كل من ملفي PDF على صفحة واحدة على الأقل. يقوم هذا بدمج محتوى الصفحة بدلاً من إضافة صفحة أخرى إلى المستند الهدف.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) من pageStampFile ورقم الصفحة المصدر 1.
1. تفعيل وضع الخلفية.
1. استدعِ [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) على الصفحة الهدف 1.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
