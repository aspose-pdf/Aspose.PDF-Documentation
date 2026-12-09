---
title: تحويل ملفات GIF و CDR و EMF المرسومة إلى PDF باستخدام C++
linktitle: تحويل الصور الإضافية إلى PDF
type: docs
weight: 65
url: /ar/cpp/convert-additional-images-to-pdf/
description: إنشاء ملفات PDF من ملفات GIF و CDR أو تحويل EMF إلى PNG قبل وضعه على صفحة PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير ملفات GIF و CDR و EMF المرسومة إلى PDF باستخدام C++
Abstract: ضع ملف GIF داخل مستطيل صفحة ثابت، حمِّل ملف CDR باستخدام خيارات مخصصة، أو حول EMF إلى تدفق PNG قبل إنشاء ملف PDF. تُكمِل هذه الأمثلة دليل تحويل الصور الحالي.
---

إنشاء ملفات PDF من ملفات GIF و CDR أو تحويل EMF إلى PNG قبل وضعه على صفحة PDF.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

لـ BMP و JPEG و PNG ووضع EMF مباشرة و DICOM و TIFF و CGM و SVG، راجع [تحويل الصور إلى PDF](/pdf/ar/cpp/convert-images-format-to-pdf/).

## تحويل GIF إلى PDF

ضع صورة GIF على صفحة PDF جديدة واحدة داخل المستطيل الثابت (0, 0, 595, 842). لا يقوم المثال بتكرار إطارات الرسوم المتحركة.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. استدعِ [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) مع مسار الإدخال و [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) يمتد عبر (0, 0, 595, 842).
1. احفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## تحويل CDR إلى PDF

حمّل ملف CorelDRAW باستخدام CdrLoadOptions واحفظ المستند الناتج كملف PDF.

1. أنشئ [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).
1. حمّل `inputFile` إلى [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام خيارات التحميل.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## تحويل EMF إلى نقطية قبل إنشاء PDF

قم بعرض EMF عبر مكتبة الرسم C++، وترميز البت ماب كـ PNG في الذاكرة، وإضافة ذلك التدفق إلى صورة PDF. هذه العملية التحويلية تحول المصدر إلى نقطية بدلاً من الاحتفاظ بالمحتوى المتجهي.

1. حمِّل الـ EMF باستخدام System::Drawing::Image::FromFile() وقم بإنشاء بت ماب.
1. احفظ الـ bitmap بصيغة PNG إلى MemoryStream وأعد ضبط موضعه إلى الصفر.
1. أنشئ PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) و [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), عيّن تدفق PNG باستخدام Image::set_ImageStream()، وأضف الصورة إلى صفحة جديدة.
1. احفظ ملف PDF بينما يبقى تدفق الصورة متاحًا.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

