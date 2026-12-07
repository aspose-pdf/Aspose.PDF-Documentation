---
title: تحويل صيغ الصور إلى PDF في C++
linktitle: تحويل الصور إلى PDF
type: docs
weight: 60
url: /ar/cpp/convert-images-format-to-pdf/
description: تحويل صور BMP و JPEG و PNG و EMF و DICOM و TIFF و CGM و SVG إلى PDF في C++ باستخدام Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء ملفات PDF من الصور النقطية والمتجهية في C++
Abstract: تعلم كيفية تحويل صور BMP و JPEG و PNG و EMF و DICOM و TIFF و CGM و SVG إلى PDF باستخدام Aspose.PDF for C++. تستخدم الأمثلة وضع الصورة أو خيارات التحميل الخاصة بالنوع وتظهر ضبط حجم الصفحة من حجم صفحة JPEG و SVG.
---

تحويل ملفات الصور إلى مستندات PDF باستخدام Aspose.PDF for C++. تُظهر هذه الأمثلة وضع الصور على صفحات PDF أو تحميل تنسيقات المتجهات باستخدام خيارات مخصصة. كما تغطي تعديل حجم صفحة SVG وأبعاد الصفحة المستمدة من صورة JPEG.

## تحويل BMP إلى PDF

ضع صورة BMP على صفحة في مستند PDF جديد.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) وقم بضبط الخاصية File إلى مسار الصورة المدخل.
1. أضف الصورة إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## تحويل JPEG إلى PDF

ضع صورة JPEG على صفحة في مستند PDF جديد.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) وقم بضبط الخاصية File إلى مسار الصورة المدخل.
1. أضف الصورة إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## تعيين أبعاد صفحة PDF من صورة JPEG

استخدم صورة نقطية (bitmap) للحصول على أبعاد JPEG وتكوين حجم صفحة PDF وهوامشها.

المصدر يضيف كائن الصورة نفسه مرتين؛ يتم الاحتفاظ به أدناه بدلاً من تصحيحه صمتًا. راجع الإخراج إذا كنت تحتاج إلى وضع صورة واحدة. أبعاد بكسل الصورة تُعيّن مباشرةً إلى أبعاد صفحة PDF؛ المثال لا يحسب حجم الصفحة من DPI الصورة.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. افتح ملف الصورة وأنشئ System::Drawing::Bitmap.
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) وإضافته إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. اضبط [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) الارتفاع والعرض من أبعاد bitmap.
1. عيّن جميع هوامش الصفحة إلى الصفر.
1. أضف الصورة إلى مجموعة الفقرات مرة أخرى، كما هو موضح في المصدر المقدم.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## تحويل PNG إلى PDF

ضع صورة PNG على صفحة في مستند PDF جديد.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) وقم بضبط الخاصية File إلى مسار الصورة المدخل.
1. أضف الصورة إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## تحويل EMF إلى PDF

ضع صورة EMF على صفحة في مستند PDF جديد.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) وقم بضبط الخاصية File إلى مسار الصورة المدخل.
1. أضف الصورة إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## تحويل DICOM إلى PDF {#convert-dicom-to-pdf}

ضع صورة DICOM على صفحة في مستند PDF جديد.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) واضبط خاصية File الخاصة به إلى مسار DICOM.
1. عيّن FileType إلى ImageFileType::Dicom.
1. أضف الصورة إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## تحويل TIFF إلى PDF عبر تدفق

حمِّل صورة TIFF bitmap ثم مرّر بيانات الصورة إلى صورة PDF عبر تدفق الذاكرة.

هذا المثال ينشئ صفحة PDF واحدة ولا يتنقل عبر إطارات TIFF. إنه ليس مثالًا على تصدير كل إطار من TIFF متعدد الصفحات.

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. افتح ملف TIFF الإدخال كتيار قابل للقراءة وأنشئ System::Drawing::Bitmap.
1. أنشئ [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) و System::IO::MemoryStream.
1. احفظ bitmap في تدفق الذاكرة باستخدام ترميز TIFF.
1. اضبط ImageStream للصورة وإضافته إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## تحويل CGM إلى PDF

قم بتحميل مصدر CGM مع خيارات خاصة بالتنسيق واحفظه كـ PDF.

1. أنشئ [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/).
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع مسار ملف الإدخال وخيارات التحميل.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## تحويل SVG إلى PDF {#convert-svg-to-pdf}

حمّل مصدر SVG مع خيارات خاصة بالتنسيق واحفظه كـ PDF.

1. أنشئ [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع مسار ملف الإدخال وخيارات التحميل.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## تحويل SVG مع تعديل حجم الصفحة

تمكين تعديل حجم الصفحة تلقائيًا واختيار محرك تحويل SVG المستخدم في المثال المرفق.

1. أنشئ [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. عيّن AdjustPageSize إلى true.
1. اضبط ConversionEngine إلى SvgLoadOptions::ConversionEngines::NewEngine.
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) من مسار SVG والخيارات.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
