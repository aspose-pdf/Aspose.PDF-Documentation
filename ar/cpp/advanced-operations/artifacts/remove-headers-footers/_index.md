---
title: إزالة مقتنيات رأس وتذييل PDF في C++
linktitle: إزالة رؤوس وتذييلات
type: docs
weight: 110
url: /ar/cpp/remove-headers-footers/
description: إزالة مقتنيات ترقيم الرأس والتذييل من الصفحة الأولى للـ PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: حذف مقتنيات ترقيم رأس وتذييل PDF في C++
Abstract: إزالة المقتنيات في الصفحة الأولى المصنفة كترقيم مع نوع فرعي رأس أو تذييل. يحافظ المثال على تصنيفات المقتنيات الأخرى ومحتوى الصفحة العادي.
---

يعالج المثال الصفحة 1 فقط ويزيل مقتنيات الترقيم ذات النوع الفرعي رأس أو تذييل. النصوص أو الصور أو التعليقات التوضيحية التي تبدو فقط ك رأس أو تذييل لا يتم اختيارها بواسطة هذا الفلتر.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## حذف مقتنيات الرأس والتذييل

احذف عناصر ترقيم الرأس والتذييل من الصفحة الأولى. تبقى العناصر من الأنواع والأنواع الفرعية الأخرى في المجموعة.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على مجموعة [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) للصفحة الأولى.
1. مرّ بترتيب عكسي من [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) إلى الفهرس 1.
1. تحقق [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) لـ Pagination و [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) لـ الرأس أو التذييل.
1. احذف التطابقات مع [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## موضوعات ذات صلة بعناصر PDF

- [إضافة رؤوس وتذييلات](/pdf/ar/cpp/artifacts-header-footer/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
