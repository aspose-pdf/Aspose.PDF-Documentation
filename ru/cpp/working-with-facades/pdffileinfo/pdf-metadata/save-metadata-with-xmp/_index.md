---
title: "Сохранение метаданных с XMP на C++"
linktitle: "Сохранение метаданных с помощью XMP"
type: docs
weight: 30
url: /ru/cpp/save-metadata-with-xmp/
description: "Сохранение метаданных с XMP на C++ с помощью фасада PdfFileInfo в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сохранить метаданные с помощью XMP с помощью фасада PdfFileInfo"
Abstract: "Установить тему, заголовок, ключевые слова и создателя и сохранить обновленную информацию о документе с помощью XMP."
---

Использовать [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Сохранение информации с помощью XMP

Установить тему, заголовок, ключевые слова и создателя и сохранить обновленную информацию о документе с помощью XMP.

1. Создайте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с путем PDF.
1. Установите тему через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с помощью примерных значений.
1. Установите заголовок через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с помощью примерных значений.
1. Установите ключевые слова через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с помощью примерных значений.
1. Установите создателя через [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с помощью примерных значений.
1. Сохраните информацию документа и XMP с помощью [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/).
1. Закройте фасад с [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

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
