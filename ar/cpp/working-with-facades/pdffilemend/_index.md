---
title: إضافة النصوص والصور إلى صفحات PDF في C++
linktitle: فئة PdfFileMend
type: docs
weight: 90
url: /ar/cpp/pdffilemend-class/
description: ضع الصور والنص المنسق على صفحات PDF وقم بتكوين التركيب أو التفاف الكلمات باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: ضع نص PDF والصور باستخدام PdfFileMend في C++.
Abstract: استخدم PdfFileMend لوضع الصور والنص المنسق عند إحداثيات صريحة. تشمل الأمثلة إعدادات التركيب، وتغليف الكلمات، ووضع النص على عدة صفحات.
---

استخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) لوضع الصور والنص المنسق على صفحات PDF وتكوين الدمج أو لف الكلمات.

في AddImage01 إلى AddImage04، يكون inputFile مسار صورة وتقوم الدالة بإنشاء صفحة PDF جديدة. أمثلة النص تقبل مسار PDF. تقوم AddText03 بإضافة ثلاث صفحات قبل إضافة النص إلى الصفحات 1 و3.

المقاطع هي وظائف مثال مستقلة مع تضمينات SDK الخاصة بها ومساحات الأسماء النموذجية. قم بتكوين Aspose.PDF for C++ SDK، زوّد بموارد الإدخال المشار إليها في العينة، واختر مسارات إخراج قابلة للكتابة. تحتفظ الأمثلة بأسماء الحقول الأصلية، وفهارس الصفحات، والإحداثيات، والخيارات.

## عمليات PdfFileMend

- [أضف صورة إلى PDF جديد](#add-an-image-to-a-new-pdf)
- [أضف صورة مع دمج مضاعف](#add-an-image-with-multiply-blending)
- [أضف صورة باستخدام دمج Exclusion وتصفية Flate](#add-an-image-with-exclusion-blending-and-flate-filtering)
- [أضف صورة مع خيارات تركيب محددة](#add-an-image-with-explicit-compositing-options)
- [إضافة نص منسق إلى صفحة](#add-formatted-text-to-a-page)
- [تعيين التفاف الكلمات للنص المنسق](#set-word-wrapping-for-formatted-text)
- [إضافة نص إلى صفحات متعددة](#add-text-to-multiple-pages)

## إضافة صورة إلى PDF جديد {#add-an-image-to-a-new-pdf}

إنشاء ملف PDF بصفحة واحدة وإضافة inputFile كصورة داخل المستطيل (10, 650, 110, 750).

1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع الصورة باستخدام [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage01(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    mender->AddImage(inputFile, 1, 10, 650, 110, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## إضافة صورة مع دمج مضاعف {#add-an-image-with-multiply-blending}

ضع صورةً على صفحة جديدة باستخدام دمج Multiply.

1. اضبط دمج الصورة والترشيح باستخدام [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/).
1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع الصورة باستخدام [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage02(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## إضافة صورة باستخدام دمج Exclusion وتصفية Flate {#add-an-image-with-exclusion-blending-and-flate-filtering}

ضع صورة على صفحة جديدة مع دمج Exclusion وتصفية Flate.

1. اضبط دمج الصورة والترشيح باستخدام [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/).
1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع الصورة باستخدام [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Exclusion, ImageFilterType::Flate);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## إضافة صورة مع خيارات تركيب محددة {#add-an-image-with-explicit-compositing-options}

ضع صورة مع دمج Multiply، وتصفية Flate، وخيار التركيب الثالث مُعيّن على false.

1. اضبط دمج الصورة والترشيح باستخدام [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/).
1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع الصورة باستخدام [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage04(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply, ImageFilterType::Flate, false);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## إضافة نص منسق إلى صفحة {#add-formatted-text-to-a-page}

أضف Welcome to Aspose! إلى الصفحة 1 عند (10, 750).

1. أنشئ محتوى النص وتنسيقه باستخدام [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع نصًا منسقًا مع [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText01(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## تعيين التفاف الكلمات للنص المنسق {#set-word-wrapping-for-formatted-text}

أضف نصًا منسقًا إلى الصفحة 1 وقم بتعيين WrapMode إلى ByWords قبل الحفظ.

1. أنشئ محتوى النص وتنسيقه باستخدام [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع نصًا منسقًا مع [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/).
1. عيّن وضع الالتفاف من خلال [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) باستخدام قيم المثال.
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Facades/WordWrapMode.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText02(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);
    mender->set_WrapMode(WordWrapMode::ByWords);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## إضافة نص إلى صفحات متعددة {#add-text-to-multiple-pages}

أضف ثلاث صفحات إلى ملف PDF الإدخالي وقم بإضافة نص منسق إلى الصفحات 1 و 3 داخل المستطيل المحدد.

1. أنشئ محتوى النص وتنسيقه باستخدام [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. أنشئ [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. ضع نصًا منسقًا مع [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->get_Pages()->Add();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    auto pageNums = MakeArray<int32_t>({1, 3});

    float llx = 10;
    float lly = 750;
    float urx = 310;
    float ury = 760;
    mender->AddText(message, pageNums, llx, lly, urx, ury);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```
