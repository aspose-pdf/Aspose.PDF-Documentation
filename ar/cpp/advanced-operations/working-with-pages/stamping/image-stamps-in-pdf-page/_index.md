---
title: إضافة طوابع الصورة إلى PDF في C++
linktitle: طوابع الصورة
type: docs
weight: 100
url: /ar/cpp/image-stamps-in-pdf-page/
description: إضافة طوابع صورة مع إعدادات الموقع والحجم والدوران والعتامة أو الجودة، وإضافة صورة خلفية بصندوق عائم باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحديد الموقع وتنسيق طوابع صورة PDF في C++
Abstract: تعلم كيفية تكوين موضع ختم الصورة، الأبعاد، الدوران، الشفافية، والجودة باستخدام Aspose.PDF for C++. كما تُضيف الأمثلة صورة خلفية عبر صندوق عائم.
---

إضافة طوابع صورة مع إعدادات الموقع والحجم والدوران والعتامة أو الجودة، وإضافة صورة خلفية بصندوق عائم باستخدام Aspose.PDF for C++.

## إضافة ختم صورة موضعٍّ

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) من imageFile.
1. عيّن وضع الخلفية، الموضع، الأبعاد، الدوران، والعتامة.
1. استدعِ [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) في الصفحة 1.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## تعيين جودة ختم الصورة

يمكن أن تؤثر إعدادات الجودة المنخفضة على مظهر الصورة. راجع الإخراج المحفوظ.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) من imageFile.
1. عيّن الجودة إلى 10.
1. استدعِ [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) في الصفحة 1.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## إضافة صورة خلفية بصندوق عائم

هذا يضيف صندوقًا عائمًا قائمًا على الفقرة بدلاً من استدعاء AddStamp().

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حدد الصفحة 1 وأنشئ [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) بحجم 200 في 100.
1. اضبط الموضع والمحاذاة والنص والحد.
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) وأسندها كـ BackgroundImage.
1. حدد لون الخلفية وأضف الصندوق إلى فقرات الصفحة.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
