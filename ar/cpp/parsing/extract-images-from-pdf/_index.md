---
title: استخراج الصور من PDF باستخدام C++
linktitle: استخراج الصور من PDF
type: docs
weight: 20
url: /ar/cpp/extract-images-from-the-pdf-file/
description: احفظ مورد صورة مضمن من صفحة PDF كملف JPEG باستخدام Aspose.PDF for C++.
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: احفظ صورة PDF مضمنة كملف JPEG في C++
Abstract: تعلم كيفية الوصول إلى مورد الصورة الأول في الصفحة الأولى من PDF باستخدام Aspose.PDF for C++. المثال يحفظ كائن XImage إلى تدفق إخراج باستخدام ترميز JPEG.
---

احفظ مورد صورة مضمن من صفحة PDF كملف JPEG باستخدام Aspose.PDF for C++.

## استخراج الصورة الأولى من الصفحة 1

تصدير صورة واحدة من مجموعة موارد الصفحة الأولى.

يجب أن يحتوي الإدخال على الصفحة 1 وعلى الأقل مورد صورة واحد عليها. المثال لا يتنقل عبر جميع الصور.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حدد الصفحة 1 واسترجع أول [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) المورد.
1. افتح تدفق إخراج قابل للكتابة.
1. احفظ الصورة باستخدام ترميز JPEG.
1. أغلق التيار.

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
