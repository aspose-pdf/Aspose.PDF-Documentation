---
title: إزالة العلامات المائية من PDF في C++
linktitle: إزالة العلامات المائية
type: docs
weight: 90
url: /ar/cpp/remove-watermarks/
description: حذف عناصر ترقيم الصفحات من النوع الفرعي للعلامة المائية في الصفحة الأولى من ملف PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: حذف عناصر العلامة المائية من الصفحة الأولى من PDF
Abstract: يصفّي المثال عناصر الصفحة الأولى حسب نوع ترقيم الصفحات والنوع الفرعي للعلامة المائية، ثم يحذف العناصر المطابقة. تبقى العلامات المائية الممثلة بنص عادي أو صور أو تعليقات توضيحية في المستند.
---

يحذف المثال من الصفحة الأولى فقط العناصر من النوع `Pagination` والنوع الفرعي `Watermark`. تبقى العلامات المائية المرئية المخزنة كنص صفحة عادي أو صور أو تعليقات توضيحية في ملف PDF. لا يتم فحص أو تعديل العناصر في الصفحات الأخرى.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## حذف عناصر العلامة المائية

تحقق من كل من النوع والنوع الفرعي قبل حذف كل قطعة من الصفحة الأولى المطابقة. يضمن التكرار العكسي عدم تخطي الإدخالات بعد الحذف.

1. افتح ملف PDF المدخل باستخدام الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على مجموعة [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) للصفحة الأولى.
1. كرّر المرور بترتيب عكسي من [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) إلى الفهرس 1.
1. تحقّق من أن نتيجة [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) هي `Pagination` وأن نتيجة [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) هي `Watermark`.
1. احذف العناصر المطابقة باستخدام [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## موضوعات ذات صلة بعناصر PDF

- [إضافة علامات مائية](/pdf/ar/cpp/add-watermarks/)
- [استخراج تفاصيل العلامة المائية](/pdf/ar/cpp/extract-watermarks/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
