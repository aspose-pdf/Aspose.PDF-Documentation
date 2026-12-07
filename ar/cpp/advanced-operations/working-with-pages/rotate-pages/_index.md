---
title: تدوير صفحات PDF في C++
linktitle: تدوير الصفحات
type: docs
weight: 90
url: /ar/cpp/rotate-pages/
description: قم بتعيين تدوير كل صفحة PDF إلى 90 درجة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تعيين كل صفحة PDF إلى تدوير بزاوية 90 درجة في C++
Abstract: تعلم كيفية التجول في مستند PDF وتعيين تدوير كل صفحة باستخدام Aspose.PDF for C++. يحدد المثال تدويرًا بزاوية 90 درجة لكل صفحة ويحفظ النتيجة.
---

قم بتعيين تدوير كل صفحة PDF إلى 90 درجة باستخدام Aspose.PDF for C++.

## تعيين جميع الصفحات إلى تدوير بزاوية 90 درجة

المثال يحدد قيمة دوران مطلقة قدرها 90 درجة بدلاً من إضافة 90 درجة إلى الدوران الحالي.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على كل [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. اضبط Rotate إلى on90 من [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
