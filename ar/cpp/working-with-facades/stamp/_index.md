---
title: تكوين طوابع صورة ونص PDF في C++
linktitle: فئة الطوابع
type: docs
weight: 150
url: /ar/cpp/stamp-class/
description: إنشاء طوابع صورة، وصفحة PDF، وطوابع نص مع التحديد، والدوران، والشفافية، واختيار الصفحة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تكوين وتطبيق كائنات طوابع PDF في C++
Abstract: استخدم واجهة Stamp مع PdfFileStamp لتطبيق الصور، صفحات PDF، والنص المنسق. تُظهر الأمثلة تكوين الأصل، الحجم، الدوران، وضعية الخلفية، الشفافية، والصفحات المستهدفة.
---

استخدام [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) لإنشاء طوابع صورة، صفحة PDF، وطوابع نصية مع الموضع، الدوران، الشفافية، واختيار الصفحات.

تستخدم هذه الأمثلة Aspose::Pdf::Facades::Stamp. زوّد ملف الصورة أو ملف PDF للستامب المطلوب؛ العينة الخاصة بصفحة PDF تستخدم الصفحة 1 من مصدر الستامب.

المقاطع هي وظائف مثال مستقلة مع تضمينات SDK الخاصة بها ومساحات الأسماء النموذجية. قم بتكوين Aspose.PDF for C++ SDK، زوّد بموارد الإدخال المشار إليها في العينة، واختر مسارات إخراج قابلة للكتابة. تحتفظ الأمثلة بأسماء الحقول الأصلية، وفهارس الصفحات، والإحداثيات، والخيارات.

## تدفقات عمل الختم

- [إضافة ختم صورة خلفية](#add-background-image-stamp)
- [إضافة ختم صورة](#add-image-stamp)
- [إضافة صفحة PDF كختم](#add-pdf-page-as-stamp)
- [إضافة ختم دوار إلى PDF](#add-rotating-stamp-to-pdf)
- [إضافة ختم إلى صفحات محددة](#add-stamp-to-specific-pages)
- [إضافة ختم نصي مع حالة النص](#add-text-stamp-with-text-state)

## إضافة ختم صورة خلفية {#add-background-image-stamp}

تطبيق ختم صورة خلف محتوى الصفحة مع شفافية 0.35، تدوير 45 درجة، حجم 160 × 80، وأصل (200, 300).

1. أنشئ [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) و [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اربط صورة الختم بـ [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. عيّن الخلفية من خلال [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن الشفافية عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن الجودة عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن الدوران عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن أبعاد ختم الصورة باستخدام [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. عيّن موضع الختم باستخدام [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. طبّق الختم المُكوَّن باستخدام [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## إضافة ختم صورة {#add-image-stamp}

قم بتطبيق ImageStamp بالمعرف 1 عند (36, 520).

1. أنشئ [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) و [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اربط صورة الختم بـ [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. عيّن معرف الختم عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن موضع الختم باستخدام [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. طبّق الختم المُكوَّن باستخدام [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## إضافة صفحة PDF كختم {#add-pdf-page-as-stamp}

استخدم الصفحة 1 من stampPdf كختم على الصفحة 1 من ملف PDF الهدف عند (36, 250).

1. أنشئ [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) و [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اربط صفحة PDF المصدر بـ [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/).
1. عيّن رقم الصفحة عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن موضع الختم باستخدام [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. طبّق الختم المُكوَّن باستخدام [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## إضافة ختم دوار إلى PDF {#add-rotating-stamp-to-pdf}

ضع ختم صورة 100 × 100 على الصفحة 1 عند نصف عرض الصفحة وارتفاعها وقم بتدويره 90 درجة.

1. أنشئ [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) و [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) و [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. اربط صورة الختم بـ [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. عيّن الخلفية من خلال [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن الصفحات عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن الدوران عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن موضع الختم باستخدام [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. اقرأ عرض الصفحة باستخدام [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. اقرأ ارتفاع الصفحة باستخدام [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. عيّن أبعاد ختم الصورة باستخدام [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. طبّق الختم المُكوَّن باستخدام [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## إضافة ختم إلى صفحات محددة {#add-stamp-to-specific-pages}

قيد طابع الصورة إلى الصفحة 1 بحجم 120×60 وإحداثيات الأصل (400, 40).

1. أنشئ [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) و [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اربط صورة الختم بـ [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. عيّن الصفحات عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. عيّن موضع الختم باستخدام [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. عيّن أبعاد ختم الصورة باستخدام [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. طبّق الختم المُكوَّن باستخدام [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## إضافة ختم نصي مع حالة النص {#add-text-stamp-with-text-state}

اربط نص الموافقة المنسق و TextState بختم وطبقه عند (36, 700) مع تدوير بزاوية 15 درجة.

1. أنشئ محتوى النص وتنسيقه باستخدام [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. اضبط مظهر النص من خلال [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/).
1. أنشئ [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) و [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اربط نص الطابع المنسق مع [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/).
1. اضبط تنسيق نص الطابع باستخدام [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/).
1. عيّن موضع الختم باستخدام [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. عيّن الدوران عبر [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) باستخدام قيم المثال.
1. طبّق الختم المُكوَّن باستخدام [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
