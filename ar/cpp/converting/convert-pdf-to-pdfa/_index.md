---
title: تحويل PDF إلى PDF/A في C++
linktitle: تحويل PDF إلى PDF/A
type: docs
weight: 100
url: /ar/cpp/convert-pdf-to-pdfa/
description: تحويل ملفات PDF إلى PDF/A-1b أو PDF/A-3a أو PDF/A-4 مع التسجيل، استبدال الخطوط، المرفقات، والوسم التلقائي.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى PDF/A باستخدام C++
Abstract: إنشاء مخرجات PDF/A مع تقارير التحويل واستبدال الخطوط الاختياري أو تضمين المرفقات أو الوسم التلقائي. مثال منفصل يتحقق من صحة PDF/A-1b دون حفظ ملف PDF محول.
---

تحويل ملفات PDF إلى PDF/A-1b أو PDF/A-3a أو PDF/A-4 مع التسجيل، استبدال الخطوط، المرفقات، والوسم التلقائي.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

أمثلة التحويل تستخدم `ConvertErrorAction::Delete`, التي يمكنها إزالة العناصر التي لا يمكن أن تتوافق مع المعيار المحدد. راجع سجل التحويل وتحقق من صحة ملف PDF المحفوظ قبل الاعتماد على التوافق الخاص به. لا تتحقق الأمثلة من قيمة الإرجاع ل `Convert()`.

## تحويل PDF إلى PDF/A-1b

حوّل إلى PDF_A_1B واكتب تقرير تحويل .log.xml بجانب ملف PDF الناتج.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استنتج `.log.xml` مسار التقرير من `outputFile`.
1. اختر `PdfFormat::PDF_A_1B` لكل [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) واستخدم `ConvertErrorAction::Delete`.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## استبدال خط مفقود

حاول العثور على AgencyFB. إذا كان مفقودًا، سجِّل SimpleFontSubstitution من AgencyFB إلى Arial قبل التحويل إلى PDF/A-1b. تأكد من تثبيت Arial.

1. ابحث عن AgencyFB باستخدام [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/). إذا كان مفقودًا، أضف a [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) من AgencyFB إلى Arial.
1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استخرج مسار تقرير التحويل واختر `PdfFormat::PDF_A_1B`.
1. استدعِ [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) مع الصيغة المحددة و `ConvertErrorAction::Delete`.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## تحويل PDF مع مرفق

افتح attachmentFile، قم بتضمينه باستخدام اسمه الأصلي ووصف Image attachment، ثم حوّله إلى PDF_A_3A. حافظ على تدفق المرفق متاحًا حتى الحفظ.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استخرج مسار تقرير التحويل وفتحه `attachmentFile` كتيار قابل للقراءة.
1. أنشئ [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) مع اسم المرفق الأصلي وأضفه إلى المستند [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/).
1. حوّل إلى `PdfFormat::PDF_A_3A` مع [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## تمكين العلامات التلقائية

قم بتكوين PdfFormatConversionOptions لـ PDF_A_1B، وفعّل AutoTaggingSettings، واختر HeadingRecognitionStrategy::Auto قبل التحويل.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) مع مسار التقرير, `PDF_A_1B`, و `ConvertErrorAction::Delete`.
1. أنشئ [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), مجموعة `EnableAutoTagging` إلى `true`, واختيار `HeadingRecognitionStrategy::Auto`.
1. اضبط إعدادات العلامات إلى خيارات التحويل ومرّر الخيارات إلى [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## تحويل PDF إلى PDF/A-4

تحويل أولاً إلى إصدار PDF 2.0 ثم إلى PDF_A_4. المثال يكتب تقارير منفصلة .pdf20.log.xml و .log.xml.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استخرج منفصل `.pdf20.log.xml` و `.log.xml` مسارات التقرير من `outputFile`.
1. استدعِ [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) لكل `PdfFormat::v_2_0`, ثم لـ `PdfFormat::PDF_A_4`, باستخدام `ConvertErrorAction::Delete` لكلا المكالمتين.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## تحقق من امتثال PDF/A-1b

استدعِ Validate() لـ PDF_A_1B واطبع نتيجتها البوليانية. هنا outputFile هو مسار تقرير التحقق، وليس ملف PDF؛ المثال لا يغيّر أو يحفظ ملف PDF المدخل.

1. افتح ملف PDF الإدخال.
1. استدعِ [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) مع مسار التقرير و [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B.
1. اطبع ما إذا نجح التحقق.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)
- [إزالة معلومات التوافق مع PDF/A](/pdf/ar/cpp/convert-pdfa-to-pdf/)

