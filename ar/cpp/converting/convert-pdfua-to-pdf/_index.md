---
title: إزالة معلومات التوافق مع PDF/UA في C++
linktitle: تحويل PDF/UA إلى PDF
type: docs
weight: 130
url: /ar/cpp/convert-pdfua-to-pdf/
description: إزالة معلومات التوافق مع PDF/UA من مستند موجود وحفظ النتيجة.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير PDF/UA إلى PDF باستخدام C++
Abstract: فتح مستند PDF/UA، وإزالة معلومات التوافق الخاصة به، وحفظه كـ PDF. لا تقوم هذه العملية بإزالة جميع علامات المستند.
---

إزالة معلومات التوافق مع PDF/UA من مستند موجود وحفظ النتيجة.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الدوال. مرّر ملف إدخال موجود ومسار وجهة قابل للكتابة؛ أنشئ أي أدلة إخراج مطلوبة أولاً. كل دالة هي مثال مستقل، ولا تنتقل خياراتها إلى أمثلة أخرى.

## إزالة معلومات التوافق مع PDF/UA

استدعِ RemovePdfUaCompliance() قبل الحفظ. إزالة معلومات الامتثال لا تُزيل بنفسها جميع وسوم المستند.

1. افتح مستند PDF/UA الإدخالي.
1. استدعِ [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. احفظ النتيجة كملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## أدلة التحويل ذات الصلة

- [تحويل PDF](/pdf/ar/cpp/converting/)

