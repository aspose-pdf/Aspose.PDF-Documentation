---
title: استخراج تفاصيل علامة مائية PDF في C++
linktitle: استخراج تفاصيل العلامة المائية
type: docs
weight: 50
url: /ar/cpp/extract-watermarks/
description: قراءة النص والمستطيل لآثار ترقيم الصفحات ذات العلامة المائية على الصفحة الأولى من PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: فحص نص علامة مائية PDF والحدود في C++
Abstract: قراءة خصائص أثر العلامة المائية على الصفحة الأولى من PDF. المثال يطبع النص والمستطيلات الحدودية لآثار Pagination ذات النوع الفرعي Watermark.
---

هذا المثال يفحص الصفحة 1 فقط. يقوم بطباعة خصائص الآثار المتطابقة للعلامة المائية بدلاً من تصدير صور العلامة المائية أو إنشاء PDF منفصل.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## قراءة نص العلامة المائية والحدود

طباعة النص والحدود لتطابق قطع ترقيم الصفحات في الصفحة الأولى. الفلتر يختار فقط النوع الفرعي Watermark.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) في الصفحة الأولى.
1. صفِّ باستخدام [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) و [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
1. اطبع [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) و [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## موضوعات ذات صلة بعناصر PDF

- [إضافة علامات مائية](/pdf/ar/cpp/add-watermarks/)
- [إزالة العلامات المائية](/pdf/ar/cpp/remove-watermarks/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
