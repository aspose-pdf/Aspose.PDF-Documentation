---
title: إضافة هوامش إلى صفحات PDF في C++
linktitle: إضافة هوامش إلى صفحات PDF
type: docs
weight: 10
url: /ar/cpp/add-margins-to-pdf-pages/
description: إضافة هوامش إلى صفحات PDF في C++ باستخدام واجهة PdfFileEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إضافة هوامش إلى صفحات PDF باستخدام واجهة PdfFileEditor
Abstract: تطبيق هوامش بقيمة 36 نقطة على كل جانب من الصفحات 1 و 3.
---

استخدام [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## إضافة هوامش إلى صفحات PDF

تطبيق هوامش بقيمة 36 نقطة على كل جانب من الصفحات 1 و 3.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. طبّق هوامش الصفحة باستخدام [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddMarginsToPdfPages(String inputFile, String outputFile)
	{
		auto pdfEditor = MakeObject<PdfFileEditor>();
		pdfEditor->AddMargins(inputFile, outputFile, MakeArray<int32_t>({ 1, 3 }), 36, 36, 36, 36);
	}
} // namespace  Facades::Examples::PDF_FileEditor
```
