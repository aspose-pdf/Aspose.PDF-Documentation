---
title: تحويل PDF إلى HTML في C++
linktitle: تحويل PDF إلى HTML
type: docs
weight: 30
url: /ar/cpp/convert-pdf-to-html/
description: تصدير ملفات PDF إلى HTML وتكوين مجلدات الصور، وتقسيم الصفحات، ورسومات SVG، وصور الخلفية، وترميز الجسم، والنص، والطبقات.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى HTML باستخدام C++
Abstract: قم بتكوين HtmlSaveOptions لتقسيم الصفحات، دلائل الموارد، رسومات SVG مضغوطة، وخلفيات صفحات PNG. تصدر المتغيّرات الإضافية body-only markup، transparent text، و marked content كطبقات.
---

تصدير ملفات PDF إلى HTML وتكوين مجلدات الصور، وتقسيم الصفحات، ورسومات SVG، وصور الخلفية، وترميز الجسم، والنص، والطبقات.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

## تحويل PDF باستخدام خيارات HTML الافتراضية

إنشاء HtmlSaveOptions وحفظ المستند باستخدام إعدادات تصدير HTML الافتراضية.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## اختر مجلد الصور

عيّن SpecialFolderForAllImages إلى دليل html_images بجوار ملف الإخراج.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SpecialFolderForAllImages` إلى الدليل النسبي للمخرجات المذكور أعلاه في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForAllImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_images");
		document->Save(outputFile, options);
	}
}
```

## اختر مجلد SVG

قم بتعيين SpecialFolderForSvgImages إلى دليل html_svg بجوار ملف الإخراج.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SpecialFolderForSvgImages` إلى الدليل النسبي للمخرجات المذكور أعلاه في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg");
		document->Save(outputFile, options);
	}
}
```

## ضغط رسومات SVG

عيّن SpecialFolderForSvgImages إلى html_svg_compressed بجانب ملف الإخراج ومكّن CompressSvgGraphicsIfAny.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `CompressSvgGraphicsIfAny` إلى `true` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SpecialFolderForSvgImages` إلى الدليل النسبي للمخرجات المذكور أعلاه في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlCompressedSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg_compressed");
		options->set_CompressSvgGraphicsIfAny(true);
		document->Save(outputFile, options);
	}
}
```

## تقسيم مخرجات HTML حسب الصفحة

تمكين SplitIntoPages لإنتاج مخرجات HTML مخصصة لكل صفحة.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SplitIntoPages` إلى `true` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlSplitPages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## استخدام خلفيات صفحة PNG للصور النقطية

قم بتعيين RasterImagesSavingMode إلى AsEmbeddedPartsOfPngPageBackground.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `RasterImagesSavingMode` إلى `HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlPngBackground(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->RasterImagesSavingMode = HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground;
		document->Save(outputFile, options);
	}
}
```

## تصدير محتوى الجسم فقط

قم بتعيين HtmlMarkupGenerationMode إلى WriteOnlyBodyContent وتمكين SplitIntoPages.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SplitIntoPages` إلى `true` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `HtmlMarkupGenerationMode` إلى `HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlBodyContent(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->HtmlMarkupGenerationMode = HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent;
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## حفظ النص الشفاف

تمكين SaveTransparentTexts و SaveShadowedTextsAsTransparentTexts.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SaveTransparentTexts` إلى `true` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `SaveShadowedTextsAsTransparentTexts` إلى `true` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlTransparentText(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SaveTransparentTexts = true;
		options->SaveShadowedTextsAsTransparentTexts = true;
		document->Save(outputFile, options);
	}
}
```

## تحويل المحتوى المعلَّم إلى طبقات

تمكين ConvertMarkedContentToLayers لتصدير HTML.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. اضبط `ConvertMarkedContentToLayers` إلى `true` في [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlLayers(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_ConvertMarkedContentToLayers(true);
		document->Save(outputFile, options);
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

