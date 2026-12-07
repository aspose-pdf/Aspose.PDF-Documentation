---
title: إزالة عناصر الخلفية لملف PDF في C++
linktitle: إزالة الخلفيات
type: docs
weight: 80
url: /ar/cpp/remove-backgrounds/
description: حذف عناصر ترقيم الصفحات من النوع الفرعي للخلفية من الصفحة الأولى لملف PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: حذف عناصر الخلفية من الصفحة الأولى في C++
Abstract: يحذف المثال من الصفحة الأولى عناصر ترقيم الصفحات من النوع الفرعي للخلفية. يمرّ على المجموعة بترتيب عكسي قبل حفظ المستند.
---

يعالج المثال الصفحة الأولى فقط ويحذف عناصر ترقيم الصفحات من النوع Pagination والنوع الفرعي Background. تبقى الخلفيات المخزنة كنص عادي أو صور أو تعليقات توضيحية في الصفحة.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## إزالة عناصر الخلفية

احذف عناصر Pagination من النوع الفرعي Background من الصفحة 1. يضمن التكرار العكسي عدم تخطي العناصر عند حذف عناصر من المجموعة.

1. افتح ملف PDF المدخل باستخدام الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على مجموعة [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) للصفحة الأولى.
1. مرّ بترتيب عكسي من [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) إلى الفهرس 1.
1. تحقّق من أن نتيجة [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) هي Pagination، وأن نتيجة [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) هي Background.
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


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## موضوعات ذات صلة بعناصر PDF

- [إضافة خلفيات](/pdf/ar/cpp/add-backgrounds/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
