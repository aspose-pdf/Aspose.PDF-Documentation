---
title: "Преобразование PDF в PDF/X на C++"
linktitle: "Преобразование PDF в PDF/X"
type: docs
weight: 115
url: /ru/cpp/convert-pdf-to-pdfx/
description: "Преобразуйте PDF-файлы в PDF/X-4 с использованием параметров преобразования, выходного намерения и необязательного профиля ICC."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспортируйте PDF в PDF/X с использованием C++"
Abstract: "Настройте преобразование PDF/X-4 с выходным намерением FOGRA39. Пример использует профиль ICC, если ожидаемый файл существует рядом с входным PDF."
---

Преобразуйте PDF-файлы в PDF/X-4 с использованием параметров преобразования, выходного намерения и необязательного профиля ICC.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Примеры конвертации используют `ConvertErrorAction::Delete`, который может удалять элементы, которые не соответствуют выбранному стандарту. Просмотрите лог конвертации и проверьте сохраненный PDF перед тем, как полагаться на его соответствие. Примеры не проверяют возвращаемое значение `Convert()`.

## Преобразование PDF в PDF/X-4

Настройте преобразование PDF_X_4 и выходное намерение FOGRA39. Если ISOcoated_v2_eci.icc существует рядом с входным PDF, назначьте его в качестве профиля ICC; в противном случае пример оставляет IccProfileFileName неустановленным.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) с путем отчета, `PDF_X_4` и `ConvertErrorAction::Delete`.
1. Если `ISOcoated_v2_eci.icc` существует рядом с входным файлом, назначьте его путь `IccProfileFileName`.
1. Установите `OutputIntent` в новый [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/), инициализированный `FOGRA39`.
1. Передайте параметры [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
