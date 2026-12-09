---
title: استبدال الصور في PDF باستخدام C++
linktitle: استبدال الصور
type: docs
weight: 40
url: /ar/cpp/replace-image-in-existing-pdf-file/
description: استبدال مورد صورة أو أول موضع صورة تم اكتشافه في الصفحة الأولى من PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحديث موارد صور PDF والمواضع في C++
Abstract: تعلم كيفية استبدال مورد الصورة الأول أو أول موضع صورة تم اكتشافه في صفحة PDF باستخدام Aspose.PDF for C++. يقوم المثالان بتحميل صورة JPEG بديلة من دليل PDF المدخل وحفظ المستند المحدث.
---

استبدال مورد صورة أو أول موضع صورة تم اكتشافه في الصفحة الأولى من PDF باستخدام Aspose.PDF for C++.

## استبدال مورد صورة

يجب أن يحتوي الإدخال على مورد صورة في الفهرس 1 في الصفحة 1. قد يؤثر استبدال مورد على كل وضع يستخدم ذلك المورد.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. افتح sample_new.jpg من دليل PDF الإدخال.
1. حدد الصفحة الأولى [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) واستدعي [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. أغلق تدفق الصورة البديلة.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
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

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## استبدال أول موضع صورة تم اكتشافه

إذا لم يتم العثور على أي موضع، يتم حفظ ملف PDF دون استبدال. يفتح العينة ملف الاستبدال قبل التحقق من المواضع.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. افتح sample_new.jpg من دليل PDF الإدخال.
1. انتقل إلى الصفحة 1 باستخدام [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. إذا كان هناك موضع، استدعِ [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) في البداية [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) مع الدفق.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. أغلق تدفق الصورة البديلة.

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
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
