---
title: تحويل PDF إلى PDF/X في C++
linktitle: تحويل PDF إلى PDF/X
type: docs
weight: 115
url: /ar/cpp/convert-pdf-to-pdfx/
description: تحويل ملفات PDF إلى PDF/X-4 باستخدام خيارات التحويل، نية الإخراج، وبروفايل ICC اختياري.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى PDF/X باستخدام C++
Abstract: تكوين تحويل PDF/X-4 باستخدام نية إخراج FOGRA39. يستخدم المثال بروفايل ICC عندما يكون الملف المتوقع موجودًا بجوار ملف PDF المدخل.
---

تحويل ملفات PDF إلى PDF/X-4 باستخدام خيارات التحويل، نية الإخراج، وبروفايل ICC اختياري.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

أمثلة التحويل تستخدم `ConvertErrorAction::Delete`, التي يمكنها إزالة العناصر التي لا يمكن أن تتوافق مع المعيار المحدد. راجع سجل التحويل وتحقق من صحة ملف PDF المحفوظ قبل الاعتماد على التوافق الخاص به. لا تتحقق الأمثلة من قيمة الإرجاع ل `Convert()`.

## تحويل PDF إلى PDF/X-4

قم بتكوين تحويل PDF_X_4 ومقصد الإخراج FOGRA39. إذا كان الملف ISOcoated_v2_eci.icc موجودًا بجانب ملف PDF الإدخال، عينّه كملف تعريف ICC؛ وإلا فإن المثال يترك IccProfileFileName غير مضبوطة.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) مع مسار التقرير, `PDF_X_4`, و `ConvertErrorAction::Delete`.
1. إذا `ISOcoated_v2_eci.icc` موجود بجانب ملف الإدخال، عيّن مساره إلى `IccProfileFileName`.
1. اضبط `OutputIntent` إلى جديد [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/) مُهيَّأ بـ `FOGRA39`.
1. مرّر الخيارات إلى [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

