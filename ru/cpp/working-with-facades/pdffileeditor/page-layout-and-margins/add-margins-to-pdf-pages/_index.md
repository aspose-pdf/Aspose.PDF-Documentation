---
title: "Добавление отступов к страницам PDF на C++"
linktitle: "Добавление отступов к страницам PDF"
type: docs
weight: 10
url: /ru/cpp/add-margins-to-pdf-pages/
description: "Добавить отступы к страницам PDF в C++ с использованием фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить отступы к страницам PDF с использованием фасада PdfFileEditor"
Abstract: "Применить отступы по 36 пунктов с каждой стороны страниц на страницах 1 и 3."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Добавление полей на страницы PDF

Применить отступы по 36 пунктов с каждой стороны страниц на страницах 1 и 3.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Примените поля страницы с [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).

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
