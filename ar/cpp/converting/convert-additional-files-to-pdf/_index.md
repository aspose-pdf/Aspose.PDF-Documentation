---
title: تحويل OFD و EPS و PCL إلى PDF باستخدام C++
linktitle: تحويل OFD و EPS و PCL إلى PDF
type: docs
weight: 85
url: /ar/cpp/convert-additional-files-to-pdf/
description: تحميل ملفات OFD و EPS و PCL مع خيارات خاصة بالتنسيق وحفظها كملف PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير OFD و EPS و PCL إلى PDF باستخدام C++
Abstract: استخدم خيارات تحميل مخصصة لإدخال OFD و PCL أو خيارات تحميل PostScript لـ EPS. يتيح مثال PCL قمع الأخطاء قبل حفظ ملف PDF.
---

تحميل ملفات OFD و EPS و PCL مع خيارات خاصة بالتنسيق وحفظها كملف PDF.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

للنص، LaTeX، Markdown، PostScript، XPS، و XML مع XSL-FO، انظر [تحويل صيغ ملفات أخرى إلى PDF](/pdf/ar/cpp/convert-other-files-to-pdf/).

## تحويل OFD إلى PDF

استخدم OfdLoadOptions لتحميل مستند OFD.

1. أنشئ [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/).
1. حمّل `inputFile` إلى [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام خيارات التحميل.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## تحويل EPS إلى PDF

استخدم PsLoadOptions لتحميل مستند Encapsulated PostScript.

1. أنشئ [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. حمّل `inputFile` إلى [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام خيارات التحميل.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## تحويل PCL إلى PDF

قم بتعيين PclLoadOptions::SupressErrors إلى true قبل تحميل ملف PCL. المثال المقدم يخفّض أخطاء تحويل PCL.

1. أنشئ [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. اضبط `SupressErrors` إلى `true` في [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. حمّل `inputFile` إلى [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام خيارات التحميل.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

