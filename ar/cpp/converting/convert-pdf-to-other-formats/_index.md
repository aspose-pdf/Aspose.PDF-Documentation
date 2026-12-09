---
title: تحويل PDF إلى صيغ ملفات أخرى في C++
linktitle: تحويل PDF إلى صيغ أخرى
type: docs
weight: 90
url: /ar/cpp/convert-pdf-to-other-formats/
description: تصدير ملفات PDF إلى EPUB و TeX والنص و XPS و XML و Markdown و MobiXML.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى صيغ أخرى باستخدام C++
Abstract: تصدير ملفات PDF باستخدام خيارات الحفظ المخصصة للصيغة أو قيم SaveFormat. مثال النص يعالج الصفحة 1 فقط، في حين أن مثال XML يتوقع إدخال PDF مُوسوم.
---

تصدير ملفات PDF إلى EPUB و TeX والنص و XPS و XML و Markdown و MobiXML.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

## تحويل PDF إلى EPUB

استخدم SaveFormat::Epub مع إعدادات تصدير EPUB الافتراضية في SDK.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اختر [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) الموضح أدناه.
1. صدّر المستند مع [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## تحويل PDF إلى TeX

احفظ ملف PDF باستخدام TeXSaveOptions.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## تصدير النص من الصفحة الأولى

استخدم TextDevice لمعالجة الصفحة 1 فقط إلى دفق الإخراج. يجب أن يحتوي الإدخال على صفحة واحدة على الأقل؛ هذا المثال لا يستخرج النص من الصفحات اللاحقة.

1. افتح ملف PDF الإدخال وأنشئ [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/).
1. افتح تدفق ملف الإخراج في وضع الإنشاء.
1. مرّر Pages[1] والتيار إلى [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process()، ثم أغلق الدفق.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## تحويل PDF إلى XPS

قم بتعيين XpsSaveOptions::UseEmbeddedTrueTypeFonts إلى true قبل الحفظ.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. اضبط `UseEmbeddedTrueTypeFonts` إلى `true` في [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## تحويل Tagged PDF إلى XML

استخدم SaveFormat::Xml مع إدخال PDF موسوم. هذا مثال على تصدير مستند، وليس تدفق عمل OCR أو تخطيط مخطط XML تعسفي.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اختر [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) الموضح أدناه.
1. صدّر المستند مع [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## تحويل PDF إلى Markdown

عيّن ResourcesDirectoryName إلى images و UseImageHtmlTag إلى true في MarkdownSaveOptions.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. اضبط `ResourcesDirectoryName` إلى `u"images"` في [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. اضبط `UseImageHtmlTag` إلى `true` في [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## تحويل PDF إلى MobiXML

استخدم SaveFormat::MobiXml لتصدير محتوى MobiXML.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اختر [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) الموضح أدناه.
1. صدّر المستند مع [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

