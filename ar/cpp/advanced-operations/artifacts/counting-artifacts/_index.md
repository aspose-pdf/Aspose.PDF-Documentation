---
title: عد عناصر تقسيم الصفحات في PDF باستخدام C++
linktitle: إحصاء العناصر
type: docs
weight: 40
url: /ar/cpp/counting-artifacts/
description: احصاء عناصر العلامة المائية، الخلفية، الرأس، والتذييل لتقسيم الصفحات في الصفحة الأولى من PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: عد عناصر تقسيم الصفحات في PDF حسب النوع الفرعي باستخدام C++
Abstract: تصفية مجموعة العناصر للصفحة الأولى إلى إدخالات التقسيم العدّ لأربعة أنماط فرعية قياسية. تقوم الدالة بطباعة الصفر للأنماط الفرعية غير الموجودة ولا تُعدِّل أو تحفظ ملف PDF.
---

فحص مجموعة العناصر للصفحة الأولى وعد الأنواع الفرعية للعلامة المائية، الخلفية، الرأس، والتذييل. تُهمل الأنواع والأنماط الفرعية الأخرى.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## احسب قطع الترقيم حسب النوع الفرعي

ابدأ بأربعة عدادات، وتجاوز القطع التي نوعها ليس Pagination، وزدّ العدّ للنوع الفرعي المعترف به. اعرض العدّات دون حفظ ملف PDF معدل.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على عناصر مجموعة [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) للصفحة الأولى.
1. تحقق [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) وتجاوز القطع غير Pagination.
1. شغّل [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) لحساب Watermark، Background، Header، و Footer.
1. اطبع العدّادات الأربعة.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## موضوعات ذات صلة بعناصر PDF

- [استخراج تفاصيل العلامة المائية](/pdf/ar/cpp/extract-watermarks/)
- [إزالة العلامات المائية](/pdf/ar/cpp/remove-watermarks/)
- [إزالة الخلفيات](/pdf/ar/cpp/remove-backgrounds/)
- [إزالة رؤوس وتذييلات](/pdf/ar/cpp/remove-headers-footers/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
