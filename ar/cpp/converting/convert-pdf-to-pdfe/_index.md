---
title: تحويل والتحقق من صحة PDF/E باستخدام C++
linktitle: تحويل PDF إلى PDF/E
type: docs
weight: 110
url: /ar/cpp/convert-pdf-to-pdfe/
description: تحويل ملفات PDF إلى PDF/E-1 والتحقق من صحة المستندات وفقًا لمعيار PDF/E-1.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى PDF/E باستخدام C++
Abstract: تحويل مستند إلى PDF/E-1 مع تقرير تحويل. التحقق من صحة PDF موجود مقابل PDF/E-1 وطباعة النتيجة دون تعديلها.
---

تحويل ملفات PDF إلى PDF/E-1 والتحقق من صحة المستندات وفقًا لمعيار PDF/E-1.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

أمثلة التحويل تستخدم `ConvertErrorAction::Delete`, التي يمكنها إزالة العناصر التي لا يمكن أن تتوافق مع المعيار المحدد. راجع سجل التحويل وتحقق من صحة ملف PDF المحفوظ قبل الاعتماد على التوافق الخاص به. لا تتحقق الأمثلة من قيمة الإرجاع ل `Convert()`.

## تحويل PDF إلى PDF/E-1

استخدم PdfFormat::PDF_E_1، اكتب تقرير تحويل بامتداد .log.xml، واحفظ ملف PDF الناتج.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استنتج `.log.xml` مسار التقرير من `outputFile`.
1. حوّل إلى `PdfFormat::PDF_E_1` مع [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) و `ConvertErrorAction::Delete`.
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

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## تحقق من توافق PDF/E-1

استدعِ الدالة Validate() لـ PDF_E_1 واطبع نتيجتها المنطقية. يحدد outputFile تقرير التحقق، وليس ملف PDF محول. لا يتم حفظ المستند المدخل أو تعديله.

1. افتح ملف PDF الإدخال.
1. استدعِ [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) مع مسار التقرير و [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. اطبع ما إذا كان المستند متوافقًا.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

