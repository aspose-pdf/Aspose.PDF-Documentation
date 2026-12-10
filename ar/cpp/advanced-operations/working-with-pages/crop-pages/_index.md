---
title: قص صفحات PDF في C++
linktitle: قص الصفحات
type: docs
weight: 40
url: /ar/cpp/crop-pages/
description: غيّر صناديق صفحات PDF أو قص الصفحة الأولى إلى موضع الصورة المكتشفة أولاً باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تعيين صناديق صفحات PDF والقص إلى حدود الصورة في C++
Abstract: تعرّف على كيفية تغيير صناديق صفحات PDF إلى مستطيل محدد باستخدام Aspose.PDF for C++. مثال آخر يقص الصفحة الأولى إلى حدود موضع الصورة المكتشفة أولاً.
---

غيّر صناديق صفحات PDF أو قص الصفحة الأولى إلى موضع الصورة المكتشفة أولاً باستخدام Aspose.PDF for C++.

## تعيين صناديق الصفحات إلى مستطيل

المثال يترك MediaBox دون تغيير. تغييرات Page-box تؤثر على المناطق المرئية أو الإنتاجية ولا تزيل المحتوى خارج الصناديق.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) باستخدام الإحداثيات المزوّدة.
1. حدد CropBox و TrimBox و ArtBox و BleedBox على الأول [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## اقتصاص إلى موضع الصورة الأول

يقوم هذا بالاقتصاص إلى موضع الصورة الأول فقط؛ لا يقوم بحساب صندوق الحد لكل النصوص أو الصور أو أي محتوى آخر.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) وقم بمعالجة الصفحة 1.
1. إذا كان هناك وضع صورة، عيّن مستطيله إلى الأول [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox.
1. إلا، اطبع أنه لم يتم العثور على صور.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
