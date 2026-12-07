---
title: استيراد وتصدير التعليقات التوضيحية في C++
linktitle: استيراد وتصدير التعليقات التوضيحية
type: docs
weight: 80
url: /ar/cpp/import-export-annotations/
description: نسخ التعليقات التوضيحية من الصفحة الأولى لملف PDF المصدر إلى مستند PDF جديد باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: نقل تعليقات PDF التوضيحية بين المستندات في C++
Abstract: تعلم كيفية نسخ التعليقات التوضيحية من الصفحة الأولى لملف PDF موجود إلى مستند PDF جديد باستخدام Aspose.PDF for C++. ينشئ المثال صفحة مقصد، ويضيف كل تعليق توضيحي مصدر باستخدام AnnotationCollection::Add، ويحفظ النتيجة.
---

يتيح لك Aspose.PDF for C++ نقل التعليقات التوضيحية بين مستندات PDF عبر مجموعة Annotations في الصفحة. المثال التالي ينسخ التعليقات التوضيحية من الصفحة الأولى لملف PDF موجود إلى صفحة في مستند جديد.

## نسخ التعليقات التوضيحية من ملف PDF إلى آخر

تقبل دالة ImportExport مسار ملف PDF المصدر ومسار ملف PDF الناتج. تقوم بإنشاء صفحة هدف فارغة وتنسخ التعليقات التوضيحية المصدرية باستخدام Add(annot, true). يطلب الوسيط true أن يتم نسخ التعليق التوضيحي بدلاً من نقله.

ينقل هذا المثال التعليقات التوضيحية فقط. لا يتم نسخ نص الصفحة المصدر، الصور، ومحتويات الصفحة الأخرى. يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل.

1. افتح ملف PDF المصدر باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ هدف [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) إلى المستند الوجهة باستخدام [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. احصل على الصفحة المصدر الأولى عبر [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. مرّ على الصفحة المصدر [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) مجموعة.
1. انسخ كل ملاحظة إلى الصفحة الوجهة باستخدام [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/), مع تمرير true كقيمة للوسيطة isCopy.
1. احفظ ملف PDF الوجهة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
