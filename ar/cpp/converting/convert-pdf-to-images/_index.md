---
title: تحويل PDF إلى صور في C++
linktitle: تحويل PDF إلى صور
type: docs
weight: 40
url: /ar/cpp/convert-pdf-to-images/
description: عرض صفحات PDF كـ BMP أو GIF أو JPEG أو PNG أو TIFF متعدد الصفحات وتصدير ملفات SVG.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى صور باستخدام C++
Abstract: قم بتحويل كل صفحة PDF إلى ملفات صور نقطية مرقمة بدقة 300 DPI أو إنشاء ملف TIFF متعدد الصفحات. تتضمن الأمثلة الإضافية تكوين خط احتياطي PNG وتصدير SVG بدون ضغط ZIP.
---

عرض صفحات PDF كـ BMP أو GIF أو JPEG أو PNG أو TIFF متعدد الصفحات وتصدير ملفات SVG.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

## عرِض كل صفحة PDF كملف BMP

قم بإنشاء جميع الصفحات بدقة 300 DPI باستخدام BmpDevice. يضيف كل اسم ملف رقم الصفحة ابتداءً من الواحد و .bmp إلى outputFile؛ استخدم بادئة مثل output/page- بدلاً من اسم ملف صورة كامل.

1. افتح ملف PDF واحصل على مجموعة الصفحات الخاصة به.
1. أنشئ جهاز الصورة باستخدام [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. كرّر من الصفحة 1 حتى عدد الصفحات وأنشئ FileStream منفصل لكل ملف إخراج مرقَّم.
1. استدعِ طريقة Process() للجهاز للصفحة الحالية، ثم أغلق تدفق الإخراج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## تحويل كل صفحة PDF إلى GIF

قم بتصيير جميع الصفحات بدقة 300 DPI باستخدام GifDevice. يضيف كل اسم ملف رقم الصفحة (بدءاً من الواحد) وملحق .gif إلى outputFile؛ قدِّم بادئاً مثل output/page- بدلاً من اسم ملف صورة كامل.

1. افتح ملف PDF واحصل على مجموعة الصفحات الخاصة به.
1. أنشئ جهاز الصورة باستخدام [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. كرّر من الصفحة 1 حتى عدد الصفحات وأنشئ FileStream منفصل لكل ملف إخراج مرقَّم.
1. استدعِ طريقة Process() للجهاز للصفحة الحالية، ثم أغلق تدفق الإخراج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## عرض كل صفحة PDF كـ JPEG

اعرض جميع الصفحات بدقة 300 DPI باستخدام JpegDevice. يضيف كل اسم ملف رقم الصفحة بدءًا من الواحد مع امتداد .jpeg إلى outputFile؛ استخدم بادئة مثل output/page- بدلاً من اسم ملف صورة كامل.

1. افتح ملف PDF واحصل على مجموعة الصفحات الخاصة به.
1. أنشئ جهاز الصورة باستخدام [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. كرّر من الصفحة 1 حتى عدد الصفحات وأنشئ FileStream منفصل لكل ملف إخراج مرقَّم.
1. استدعِ طريقة Process() للجهاز للصفحة الحالية، ثم أغلق تدفق الإخراج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## تحويل كل صفحة PDF إلى PNG

قم بتصيير جميع الصفحات بدقة 300 DPI باستخدام PngDevice. يضيف كل اسم ملف رقم الصفحة (بدءًا من واحد) وامتداد .png إلى outputFile؛ قدم بادئة مثل output/page- بدلاً من اسم ملف صورة كامل.

1. افتح ملف PDF واحصل على مجموعة الصفحات الخاصة به.
1. أنشئ جهاز الصورة باستخدام [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. كرّر من الصفحة 1 حتى عدد الصفحات وأنشئ FileStream منفصل لكل ملف إخراج مرقَّم.
1. استدعِ طريقة Process() للجهاز للصفحة الحالية، ثم أغلق تدفق الإخراج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## توليد PNG بخط احتياطي

قم بعرض كل صفحة بدقة 300 DPI بعد تعيين RenderingOptions::DefaultFontName إلى Arial. تأكد من توفر Arial. يُضاف رقم الصفحة و .png إلى أسماء الإخراج في outputFile.

1. افتح ملف PDF وأنشئ [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) مع [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. أنشئ [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/), اضبط DefaultFontName إلى Arial، وعيّن الخيارات إلى الجهاز.
1. تجول عبر جميع الصفحات، عالج كل صفحة إلى تدفق PNG مرقّم، ثم أغلق التدفق.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## تصدير PDF إلى SVG

قم بتعطيل CompressOutputToZipArchive واضبط TreatTargetFileNameAsDirectory على true. مرّر دليلًا هدفًا كـ outputFile؛ هذا المثال يكتب إخراج SVG بدلاً من أرشيف ZIP.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. اضبط `CompressOutputToZipArchive` إلى `false` في [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. اضبط `TreatTargetFileNameAsDirectory` إلى `true` في [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## تحويل جميع الصفحات إلى ملف TIFF واحد

قم بتحويل الصفحات من 1 إلى عدد صفحات المستند إلى ملف TIFF واحد بدقة 300 DPI. استخدم ضغط LZW، عمق اللون الافتراضي، و SkipBlankPages=false للاحتفاظ بالصفحات الفارغة.

1. افتح ملف PDF وأنشئ [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. اضبط الضغط إلى LZW، العمق إلى الافتراضي، وتخطي الصفحات الفارغة إلى false.
1. أنشئ [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) مع [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) وإعدادات.
1. عالج المستند من الصفحة 1 حتى عدد الصفحات إلى تدفق إخراج واحد، ثم أغلقه.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

