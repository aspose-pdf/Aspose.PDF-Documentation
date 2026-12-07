---
title: تحويل PDF/A إلى PDF قياسي في C\u002B\u002B
linktitle: تحويل PDF/A إلى PDF
type: docs
weight: 120
url: /ar/cpp/convert-pdfa-to-pdf/
description: إزالة معلومات امتثال PDF/A وحفظ مستند PDF قياسي في C\u002B\u002B باستخدام Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إزالة معلومات امتثال PDF/A وحفظ ملفات PDF عادية في C\u002B\u002B
Abstract: تعلم كيفية فتح مستند PDF/A موجود وإزالة معلومات الامتثال الخاصة به باستخدام Aspose.PDF for C\u002B\u002B. يستخدم المثال واجهة برمجة التطبيقات Document API لحفظ النتيجة كملف PDF عادي.
---

استخدم Aspose.PDF for C\u002B\u002B لإزالة معلومات امتثال PDF/A من مستند PDF/A موجود وحفظ النتيجة كملف PDF عادي. يستخدم المثال التالي واجهة برمجة التطبيقات Document API بدلاً من خيار تحميل محدد للصيغة.

## إزالة معلومات الامتثال لـ PDF/A

افتح مستند PDF/A وأزل معلومات الامتثال لـ PDF/A قبل الحفظ.

تقوم هذه العملية بإزالة معلومات الامتثال لـ PDF/A. ولا تقوم بتحويل المستند إلى معيار أرشيف PDF آخر.

1. افتح ملف PDF/A المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
