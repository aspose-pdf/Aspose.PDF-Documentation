---
title: تحويل PDF إلى جداول بيانات في C++
linktitle: تحويل PDF إلى جداول بيانات
type: docs
weight: 20
url: /ar/cpp/convert-pdf-to-excel/
description: تصدير ملفات PDF إلى XLSX أو XLSM أو CSV أو ODS أو SpreadsheetML وتكوين خيارات ورقة العمل والعمود.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF إلى جداول البيانات باستخدام C++
Abstract: حدد صيغ إخراج جداول البيانات باستخدام ExcelSaveOptions. تطلب إصدارات XLSX عمودًا أوليًا فارغًا أو عدد أوراق عمل أقل، بينما تصدر الأمثلة الأخرى XLSM و CSV و ODS و SpreadsheetML 2003.
---

تصدير ملفات PDF إلى XLSX أو XLSM أو CSV أو ODS أو SpreadsheetML وتكوين خيارات ورقة العمل والعمود.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

## تحويل PDF إلى XLSX

حدد ExcelSaveOptions::ExcelFormat::XLSX.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::XLSX` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsx(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	document->Save(outputFile, options);
}
}
```

## إدراج عمود أول فارغ

اضبط InsertBlankColumnAtFirst على true لإخراج XLSX.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::XLSX` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `InsertBlankColumnAtFirst` إلى `true` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxWithBlankColumn(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_InsertBlankColumnAtFirst(true);
	document->Save(outputFile, options);
}
}
```

## قلل عدد أوراق العمل

عيّن MinimizeTheNumberOfWorksheets إلى true لإخراج XLSX. المثال يطلب عددًا أقل من أوراق العمل دون دمج محتوى ورقة العمل يدويًا.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::XLSX` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `MinimizeTheNumberOfWorksheets` إلى `true` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxSingleWorksheet(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_MinimizeTheNumberOfWorksheets(true);
	document->Save(outputFile, options);
}
}
```

## تحويل PDF إلى XLSM

اختر ExcelFormat::XLSM. لا يضيف هذا المثال ماكرو VBA.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::XLSM` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsm(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSM);
	document->Save(outputFile, options);
}
}
```

## تحويل PDF إلى CSV

اختر ExcelFormat::CSV لحفظ الناتج الجدولي.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::CSV` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToCsv(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::CSV);
		document->Save(outputFile, options);
	}
}
```

## تحويل PDF إلى ODS

حدد ExcelFormat::ODS لإخراج جدول بيانات OpenDocument.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::ODS` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToOds(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::ODS);
		document->Save(outputFile, options);
	}
}
```

## تحويل PDF إلى SpreadsheetML

حدد ExcelFormat::XMLSpreadSheet2003 لتنسيق جدول البيانات XML.

1. افتح ملف PDF الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. اضبط `Format` إلى `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003` في [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), مع تمرير مسار الإخراج والخيارات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSpreadsheetMl(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003);
		document->Save(outputFile, options);
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

