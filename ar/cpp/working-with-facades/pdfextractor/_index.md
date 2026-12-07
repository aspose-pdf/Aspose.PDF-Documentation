---
title: استخراج نص PDF والصور والمرفقات في C++
linktitle: فئة PdfExtractor
type: docs
weight: 80
url: /ar/cpp/pdfextractor-class/
description: تحقق من توفّر المحتوى واستخراج نص الصفحات والصور ومرفقات الملفات باستخدام واجهات برمجة التطبيقات facade APIs باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: استخراج محتوى PDF والمرفقات في C++
Abstract: استخدم PdfExtractor لاسترجاع النص، وموارد الصور، والمرفقات المضمَّنة. تُظهر الأمثلة اختيار الصفحات، أوضاع الاستخراج، إخراج التدفق، وفحوصات وجود المحتوى.
---

استخدام [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) لفحص توافر المحتوى واستخراج نص الصفحة والصور والمرفقات باستخدام واجهات برمجة التطبيقات facade.

أنشئ مجلد outputDir قابل للكتابة قبل تشغيل الأمثلة التي تكتب فيه. تتطلب عينات الصفحات المحددة الصفحات 2 أو من 2 إلى 3. الاسترجاع يستعيد المحتوى الموجود؛ استخراج النص لا يقوم بعملية OCR.

المقاطع هي وظائف مثال مستقلة مع تضمينات SDK الخاصة بها ومساحات الأسماء النموذجية. قم بتكوين Aspose.PDF for C++ SDK، زوّد بموارد الإدخال المشار إليها في العينة، واختر مسارات إخراج قابلة للكتابة. تحتفظ الأمثلة بأسماء الحقول الأصلية، وفهارس الصفحات، والإحداثيات، والخيارات.

## تدفقات عمل PdfExtractor

- [تحقق مما إذا كان PDF يحتوي على نص أو صور](#check-if-pdf-contains-text-or-images)
- [استخراج المرفقات](#extract-attachments)
- [استخراج الصور وضع استخراج الصور](#extract-images-image-extraction-mode)
- [استخراج الصور من صفحة معينة](#extract-images-particular-page)
- [استخراج الصور من نطاق الصفحات](#extract-images-range-pages)
- [استخراج الصور من تدفقات PDF الكاملة](#extract-images-whole-pdf-streams)
- [استخراج الصور من ملف PDF كامل](#extract-images-whole-pdf)
- [استخراج وضع استخراج النص](#extract-text-extraction-mode)
- [استخراج النص](#extract-text)

## تحقق مما إذا كان PDF يحتوي على نص أو صور {#check-if-pdf-contains-text-or-images}

ابدأ استخراج النص والصورة وطباعة ما إذا كان ملف PDF يحتوي على أيٍ من نوعي المحتوى.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. جهّز استخراج النص باستخدام [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. تحقق من صفحة أخرى من النص مع [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. جهّز استخراج الصورة باستخدام [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. تحقق من صورة أخرى باستخدام [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. اطبع النتائج أو رسائل التشخيص المعروضة في المثال.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CheckIfPdfContainsTextOrImages(String inputFile)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractText();
		auto containsText = pdfExtractor->HasNextPageText();

		pdfExtractor->ExtractImage();

		auto containsImage = pdfExtractor->HasNextImage();

		String content = containsText ? (containsImage ? u"both text and image" : u"text only")
			: (containsImage ? u"image only" : u"neither text nor image");
		std::cout << "PDF contains " << content << std::endl;
	}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج المرفقات {#extract-attachments}

استخرج المرفقات واكتبها إلى outputDir عندما تكون أسماء المرفقات موجودة.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. جهّز استخراج المرفقات باستخدام [PdfExtractor::ExtractAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractattachment/).
1. اقرأ أسماء المرفقات باستخدام [PdfExtractor::GetAttachNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachnames/).
1. اكتب المرفقات باستخدام [PdfExtractor::GetAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachment/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ExtractAttachments(String inputFile, String outputDir)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractAttachment();

		if (pdfExtractor->GetAttachNames()->get_Count() > 0)
		{
			pdfExtractor->GetAttachment(outputDir);
		}
	}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج الصور وضع استخراج الصور {#extract-images-image-extraction-mode}

حدد وضع DefinedInResources واكتب الصور المستخرجة كملفات PNG مرقمة.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اضبط وضع استخراج الصورة عبر [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) باستخدام قيم المثال.
1. جهّز استخراج الصورة باستخدام [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. تحقق من صورة أخرى باستخدام [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/ExtractImageMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesImageExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractImageMode(ExtractImageMode::DefinedInResources);
    pdfExtractor->ExtractImage();

    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.png");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Png());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج الصور من صفحة معينة {#extract-images-particular-page}

استخرج الصور من الصفحة 2 واكتب ملفات JPEG مرقمة.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. عيّن صفحة البدء عبر [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) باستخدام قيم المثال.
1. عيّن الصفحة النهائية عبر [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) باستخدام قيم المثال.
1. جهّز استخراج الصورة باستخدام [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. تحقق من صورة أخرى باستخدام [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesParticularPage(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(2);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج الصور من نطاق الصفحات {#extract-images-range-pages}

استخراج الصور من الصفحات 2 إلى 3 وكتابة ملفات JPEG مرقمة.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. عيّن صفحة البدء عبر [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) باستخدام قيم المثال.
1. عيّن الصفحة النهائية عبر [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) باستخدام قيم المثال.
1. جهّز استخراج الصورة باستخدام [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. تحقق من صورة أخرى باستخدام [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesRangePages(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(3);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج الصور من تدفقات PDF الكاملة {#extract-images-whole-pdf-streams}

استخراج الصور من ملف PDF وكتابة كل صورة JPEG عبر تدفق ملف.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. جهّز استخراج الصورة باستخدام [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. تحقق من صورة أخرى باستخدام [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDFStreams(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج الصور من ملف PDF كامل {#extract-images-whole-pdf}

استخراج الصور من ملف PDF مباشرة إلى مسارات JPEG مرقمة.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. جهّز استخراج الصورة باستخدام [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. تحقق من صورة أخرى باستخدام [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDF(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        ++index;
        pdfExtractor->GetNextImage((outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg"));
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج وضع استخراج النص {#extract-text-extraction-mode}

قم بتعيين وضع الاستخراج إلى القيمة الرقمية 1 واكتب النص من كل صفحة مستخرجة في ملف منفصل.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. عيّن وضع استخراج النص عبر [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) باستخدام قيم المثال.
1. جهّز استخراج النص باستخدام [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. تحقق من صفحة أخرى من النص مع [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. اكتب كل صفحة من النص مع [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractTextExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractTextMode(1);
    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText(
            (outputDir + u"/" + String(u"sample") + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## استخراج النص {#extract-text}

اكتب نص الصفحة المستخرج إلى ملفات نصية مُرقَّمة.

1. أنشئ [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. جهّز استخراج النص باستخدام [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. تحقق من صفحة أخرى من النص مع [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. اكتب كل صفحة من النص مع [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractText(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText((outputDir + u"/" + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```
