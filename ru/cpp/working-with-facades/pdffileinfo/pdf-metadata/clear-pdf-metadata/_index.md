---
title: "Очистка метаданных PDF на C++"
linktitle: "Очистка метаданных PDF"
type: docs
weight: 10
url: /ru/cpp/clear-pdf-metadata/
description: "Очистка метаданных PDF в C++ с помощью фасада PdfFileInfo в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Очистка метаданных PDF с использованием фасада PdfFileInfo"
Abstract: "Очистка информации о документе, сохранение результатов и закрытие PdfFileInfo."
---

Для выполнения этой задачи используйте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Очистка метаданных PDF

Очистка информации о документе, сохранение результатов и закрытие PdfFileInfo.

1. Создайте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с путём ввода PDF.
1. Очистите информацию о документе с помощью [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/).
1. Сохраните полученный PDF с помощью [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`.
1. Закройте фасад с помощью [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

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
