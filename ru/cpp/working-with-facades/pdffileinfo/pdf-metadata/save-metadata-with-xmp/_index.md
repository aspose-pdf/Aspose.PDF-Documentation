---
title: "Сохранение метаданных с использованием XMP в C++"
linktitle: "Сохранение метаданных с помощью XMP"
type: docs
weight: 30
url: /ru/cpp/save-metadata-with-xmp/
description: "Сохранение метаданных с использованием XMP в C++ с помощью фасада PdfFileInfo в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сохранение метаданных с использованием XMP с помощью фасада PdfFileInfo"
Abstract: "Установка темы, заголовка, ключевых слов и создателя, а также сохранение обновленной информации о документе с помощью XMP."
---

Для выполнения этой задачи используйте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Сохранение информации с использованием XMP

Установка темы, заголовка, ключевых слов и создателя, а также сохранение обновленной информации о документе с помощью XMP.

1. Создайте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с путём ввода PDF.
1. Установка темы через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с использованием примеров значений.
1. Установка заголовка через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с использованием примеров значений.
1. Установка ключевых слов через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с использованием примеров значений.
1. Установка создателя через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с использованием примеров значений.
1. Сохранение информации о документе и XMP с помощью [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/).
1. Закройте фасад с помощью [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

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
