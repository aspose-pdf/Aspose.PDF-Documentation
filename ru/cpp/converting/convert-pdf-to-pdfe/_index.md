---
title: "Преобразование PDF в PDF/E-1 и проверка соответствия на C++"
linktitle: "Преобразование в PDF/E-1 и проверка"
type: docs
weight: 110
url: /ru/cpp/convert-pdf-to-pdfe/
description: "Конвертируйте PDF в PDF/E-1 и проверяйте документы в соответствии со стандартом PDF/E-1."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в PDF/E с использованием C++"
Abstract: "Конвертируйте документ в PDF/E-1 с отчетом о конвертации. Проверьте существующий PDF на соответствие PDF/E-1 и распечатайте результат без изменения."
---

Конвертируйте PDF в PDF/E-1 и проверяйте документы в соответствии со стандартом PDF/E-1.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Примеры конвертации используют `ConvertErrorAction::Delete`, который может удалять элементы, которые не соответствуют выбранному стандарту. Просмотрите лог конвертации и проверьте сохраненный PDF перед тем, как полагаться на его соответствие. Примеры не проверяют возвращаемое значение `Convert()`.

## Преобразование PDF в PDF/E-1

Используйте PdfFormat::PDF_E_1, создайте отчет о конвертации в формате .log.xml и сохраните полученный PDF.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите путь к отчету `.log.xml` из `outputFile`.
1. Конвертируйте в `PdfFormat::PDF_E_1` с использованием [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) и `ConvertErrorAction::Delete`.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Проверка соответствия PDF/E-1

Вызовите Validate() для PDF_E_1 и распечатайте его булев результат. outputFile указывает на отчет о проверке, а не на преобразованный PDF. Входной документ не сохраняется или не изменяется.

1. Откройте входной PDF.
1. Вызовите [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) с путем отчета и [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. Распечатайте, соответствует ли документ.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
