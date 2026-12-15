---
title: "Преобразование PDF в PDF/A на C++"
linktitle: "Преобразование PDF в PDF/A"
type: docs
weight: 100
url: /ru/cpp/convert-pdf-to-pdfa/
description: "Конвертируйте PDF в PDF/A-1b, PDF/A-3a или PDF/A-4 с логированием, заменой шрифтов, вложениями и автоматической маркировкой."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в PDF/A с использованием C++"
Abstract: "Создайте PDF/A с отчетами о конвертации и необязательной заменой шрифтов, встраиванием вложений или автоматической маркировкой. Отдельный пример проверяет PDF/A-1b без сохранения конвертированного PDF."
---

Конвертируйте PDF в PDF/A-1b, PDF/A-3a или PDF/A-4 с логированием, заменой шрифтов, вложениями и автоматической маркировкой.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Примеры конвертации используют `ConvertErrorAction::Delete`, который может удалять элементы, которые не соответствуют выбранному стандарту. Просмотрите лог конвертации и проверьте сохраненный PDF перед тем, как полагаться на его соответствие. Примеры не проверяют возвращаемое значение `Convert()`.

## Преобразование PDF в PDF/A-1b

Конвертируйте в PDF_A_1B и создайте отчет .log.xml о конвертации рядом с выходным PDF.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите путь к отчету `.log.xml` из `outputFile`.
1. Выберите `PdfFormat::PDF_A_1B` для [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) и используйте `ConvertErrorAction::Delete`.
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

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Замена отсутствующего шрифта

Попробуйте найти AgencyFB. Если он отсутствует, зарегистрируйте SimpleFontSubstitution от AgencyFB к Arial перед конвертацией в PDF/A-1b.. Убедитесь, что Arial установлен.

1. Найдите AgencyFB с помощью [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/). Если он отсутствует, добавьте [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) от AgencyFB к Arial.
1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите путь отчета о конвертации и выберите `PdfFormat::PDF_A_1B`.
1. Вызовите [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) с выбранным форматом и `ConvertErrorAction::Delete`.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Преобразование PDF с приложением

Открыть вложение, встроить его с оригинальным именем файла и описанием Image attachment, затем преобразовать в PDF_A_3A. Сохранить поток вложения до сохранения.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите путь отчета о конвертации и откройте `attachmentFile` как поток для чтения.
1. Создайте [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) с оригинальным именем вложения и добавьте его в документ [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/).
1. Преобразуйте в `PdfFormat::PDF_A_3A` с [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Включение автоматического добавления тегов

Настроить PdfFormatConversionOptions для PDF_A_1B, включить AutoTaggingSettings и выбрать HeadingRecognitionStrategy::Auto перед конвертацией.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) с путем отчета, `PDF_A_1B` и `ConvertErrorAction::Delete`.
1. Создайте [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), установите `EnableAutoTagging` в `true` и выберите `HeadingRecognitionStrategy::Auto`.
1. Назначьте настройки маркировки на параметры конвертации и передайте эти параметры [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Преобразование PDF в PDF/A-4

Сначала конвертируйте в PDF версии 2.0, а затем в PDF_A_4. Пример записывает отдельные .pdf20.log.xml и .log.xml отчеты.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите отдельные пути отчетов `.pdf20.log.xml` и `.log.xml` из `outputFile`.
1. Вызовите [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) для `PdfFormat::v_2_0`, затем для `PdfFormat::PDF_A_4`, используя `ConvertErrorAction::Delete` для обоих вызовов.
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

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Проверка соответствия PDF/A-1b

Вызовите Validate() для PDF_A_1B и напечатайте его логический результат. Здесь outputFile — это путь к отчету о проверке, а не файл PDF; пример не модифицирует или не сохраняет входной PDF.

1. Откройте входной PDF.
1. Вызовите [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) с путем отчета и [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B.
1. Выведите, успешно ли прошла проверка.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
- [Удалите PDF/A Информацию о соответствии](/pdf/ru/cpp/convert-pdfa-to-pdf/)
