---
title: استخراج الصور من PDF باستخدام C++
linktitle: استخراج الصور
type: docs
weight: 30
url: /ar/cpp/extract-images-from-pdf-file/
description: احفظ صورة PDF مضمنة، استخرج الصور التي تقع مواضعها في منطقة، واقرأ النص البديل للصورة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير صور PDF وقراءة النص البديل في C++
Abstract: تعرف على كيفية حفظ صورة PDF مضمنة وتصفية مواضع الصور حسب منطقة الصفحة باستخدام Aspose.PDF for C++. مثال منفصل يقرأ النص البديل ويطبع العنصر الأول المسترجع لكل موضع مكتشف.
---

احفظ صورة PDF مضمنة، استخرج الصور التي تقع مواضعها في منطقة، واقرأ النص البديل للصورة باستخدام Aspose.PDF for C++.

## حفظ الصورة الأولى

يجب أن يحتوي الإدخال على مورد صورة واحد على الأقل في الصفحة 1. هذا يصدر صورة مدمجة، وليس صفحة مُعالجة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ تدفق ملف إخراج.
1. حدد الأول [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) المورد في الصفحة 1.
1. استدعِ [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) على الصورة باستخدام تدفق الإخراج.
1. أغلق التيار.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## استخراج الصور الموضوعة داخل منطقة

على سبيل المثال، يصبح image_index.jpg إلى image_1.jpg، image_2.jpg، وهكذا. تقوم الدالة بتصفية المواضع وفقًا لمستطيلاتها وتصدير الصور المدمجة بالكامل؛ لا تقص بكسلات الصورة إلى المنطقة.

1. يتطلب اسم ملف إخراج يحتوي على النص الحرفي index.
1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انتقل إلى الصفحة 1 باستخدام [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. أنشئ منطقة [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) من (0, 0) إلى (590, 590).
1. تحقق مما إذا كانت كل من زوايا الموضع السفلية اليسرى والعليا اليمنى موجودة داخل المنطقة.
1. لكل مطابقة [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/), احفظها [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) إلى تدفق إخراج مرقم.
1. أغلق كل تدفق إخراج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## قراءة النص البديل للصورة

معامل outputFile غير مستخدم: هذه الدالة تكتب إلى وحدة التحكم. إنها تطبع العنصر الأول فقط من النص البديل المعاد لكل موضع. استخدم نسخة SDK تكشف عن GetAlternativeText().

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انتقل إلى الصفحة 1 باستخدام [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. مرّ على المكتشف [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) الكائنات.
1. استدعِ [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) على كل [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) مع الصفحة.
1. اطبع العنصر الأول المعاد، أو سلسلة فارغة إذا لم يتم إرجاع أي عنصر.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
