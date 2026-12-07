---
title: مسح بيانات تعريف PDF في C++
linktitle: مسح بيانات تعريف PDF
type: docs
weight: 10
url: /ar/cpp/clear-pdf-metadata/
description: مسح بيانات تعريف PDF في C++ باستخدام PdfFileInfo facade في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: مسح بيانات تعريف PDF باستخدام PdfFileInfo Facade
Abstract: مسح معلومات المستند، حفظ الناتج، وإغلاق PdfFileInfo.
---

استخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## مسح بيانات تعريف PDF

مسح معلومات المستند، حفظ الناتج، وإغلاق PdfFileInfo.

1. أنشئ [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) مع مسار PDF الإدخال.
1. مسح معلومات المستند باستخدام [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`.
1. أغلق الواجهة باستخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ClearPdfMetadata(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->ClearInfo();
		pdfInfo->Save(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
