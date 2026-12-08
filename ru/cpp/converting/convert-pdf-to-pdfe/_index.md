---
title: "Преобразование и проверка PDF/E на C++"
linktitle: "Преобразование PDF в PDF/E"
type: docs
weight: 110
url: /ru/cpp/convert-pdf-to-pdfe/
description: "Преобразовать PDF-файлы в PDF/E-1 и проверить документы на соответствие стандарту PDF/E-1."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в PDF/E с использованием C++"
Abstract: "Конвертировать документ в PDF/E-1 с отчетом о конвертации. Проверить существующий PDF на соответствие PDF/E-1 и распечатать результат без изменения документа."
---

Преобразовать PDF-файлы в PDF/E-1 и проверить документы на соответствие стандарту PDF/E-1.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Примеры конвертации используют `ConvertErrorAction::Delete`, который может удалять элементы, которые не соответствуют выбранному стандарту. Просмотрите лог конвертации и проверьте сохраненный PDF перед тем, как полагаться на его соответствие. Примеры не проверяют возвращаемое значение `Convert()`.

## Преобразование PDF в PDF/E-1

Использовать PdfFormat::PDF_E_1, записать отчет о конвертации в формат .log.xml и сохранить полученный PDF.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите путь к отчету `.log.xml` из `outputFile`.
1. Конвертируйте в `PdfFormat::PDF_E_1` с использованием [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) и `ConvertErrorAction::Delete`.
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Проверить соответствие PDF/E-1

Вызвать Validate() для PDF_E_1 и распечатать его логический результат. outputFile определяет отчет о проверке, а не конвертированный PDF. Исходный документ не сохраняется или не изменяется.

1. Откройте входной PDF.
1. Вызовите [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) с путем отчета и [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. Вывести, соответствует ли документ.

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

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
