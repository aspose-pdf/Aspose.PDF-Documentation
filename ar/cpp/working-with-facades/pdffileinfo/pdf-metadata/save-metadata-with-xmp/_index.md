---
title: احفظ البيانات الوصفية باستخدام XMP في C++
linktitle: احفظ البيانات الوصفية باستخدام XMP
type: docs
weight: 30
url: /ar/cpp/save-metadata-with-xmp/
description: احفظ البيانات الوصفية باستخدام XMP في C++ مع واجهة PdfFileInfo في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: احفظ البيانات الوصفية باستخدام XMP مع واجهة PdfFileInfo
Abstract: حدد الموضوع والعنوان والكلمات المفتاحية والمُنشئ واحفظ معلومات الوثيقة المحدثة باستخدام XMP.
---

استخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## حفظ المعلومات باستخدام XMP

حدد الموضوع والعنوان والكلمات المفتاحية والمُنشئ واحفظ معلومات الوثيقة المحدثة باستخدام XMP.

1. أنشئ [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) مع مسار PDF الإدخال.
1. عيّن الموضوع عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) باستخدام قيم المثال.
1. عيّن العنوان عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) باستخدام قيم المثال.
1. عيّن الكلمات المفتاحية عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) باستخدام قيم المثال.
1. عيّن المُنشئ عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) باستخدام قيم المثال.
1. احفظ معلومات المستند و XMP باستخدام [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/).
1. أغلق الواجهة باستخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void SaveInfoWithXmp(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->set_Subject(u"Aspose PDF for C++");
		pdfInfo->set_Title(u"Aspose PDF for C++");
		pdfInfo->set_Keywords(u"Aspose, PDF, C++");
		pdfInfo->set_Creator(u"Aspose Team");
		pdfInfo->SaveNewInfoWithXmp(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
