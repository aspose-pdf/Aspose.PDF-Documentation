---
title: إضافة صور إلى PDF باستخدام C++
linktitle: إضافة صور
type: docs
weight: 10
url: /ar/cpp/add-image-to-existing-pdf-file/
description: إنشاء ملفات PDF تحتوي على صور باستخدام مستطيل الصفحة، عوامل الرسم، ضغط Flate، أو النص البديل مع Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إدراج صور في صفحات PDF جديدة باستخدام C++
Abstract: تعلم كيفية إنشاء صفحات PDF تحتوي على صور باستخدام Aspose.PDF for C++. تستخدم الأمثلة مستطيلات الصفحات، وعوامل الرسم، وضغط Flate، ومحاولة تعيين النص البديل.
---

إنشاء ملفات PDF تحتوي على صور باستخدام مستطيل الصفحة، عوامل الرسم، ضغط Flate، أو النص البديل مع Aspose.PDF for C++.

## إضافة صورة إلى صفحة جديدة

في هذه الأمثلة الأربعة، inputFile هو ملف صورة والنتيجة هي PDF تم إنشاؤه حديثًا.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. عرّف [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) مع الإحداثيات (20, 730, 120, 830).
1. استدعِ [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) على [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) مع مسار صورة الإدخال والمستطيل.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## رسم صورة باستخدام عوامل PDF

المصفوفة تقوم بتكبير الصورة لتتناسب مع عرض الصفحة وتوسيطها عمودياً. يمكن أن تمتد صورة طويلة إلى ما وراء حدود الصفحة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وفتح تدفق صورة الإدخال.
1. أضف صفحة واضبط حجمها إلى 842 × 595 نقطة.
1. أضف الدفق إلى [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) واحتفظ باسم المورد المرتجع.
1. احسب ارتفاع الصورة على عرض الصفحة من [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) نسبة أبعاد البكسل.
1. أضف [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), و [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) المشغلات إلى محتويات الصفحة.
1. أغلق تدفق الصورة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## إضافة صورة بضغط Flate

يمكن للمصفوفة المربعة الثابتة تغيير نسبة العرض المعروضة لصورة غير مربعة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), افتح تدفق الصورة, وأضف صفحة.
1. أضف الصورة إلى [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) مع [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) تعيين إلى Flate.
1. أضف [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) و [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) تحجيم الصورة إلى 600 × 600 نقطة.
1. ارسم المورد المسمى باستخدام [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) واستعادة حالة الرسومات باستخدام [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. أغلق تدفق الصورة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## إضافة نص بديل إلى صورة

تحاول هذه المثال تعيين النص البديل وتُبلغ عما إذا كان ذلك ناجحًا. لا تتحقق من توافق PDF/UA. استخدم إصدار SDK يُظهر TrySetAlternativeText().

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة بحجم 842 × 595 نقطة.
1. استدعِ [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) على [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) باستخدام مستطيل يغطي الصفحة.
1. حدد الأول [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) المورد والاستدعاء [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) مع الوصف والصفحة.
1. اطبع علامة النجاح التي تم إرجاعها.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
