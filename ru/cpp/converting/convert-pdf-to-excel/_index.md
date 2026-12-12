---
title: "Преобразование PDF в электронные таблицы на C++"
linktitle: "Преобразование PDF в электронные таблицы"
type: docs
weight: 20
url: /ru/cpp/convert-pdf-to-excel/
description: "Экспортируйте PDF в XLSX, XLSM, CSV, ODS или SpreadsheetML и настройте параметры листа и столбцов."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в электронные таблицы с использованием C++"
Abstract: "Выберите форматы вывода электронных таблиц с помощью ExcelSaveOptions. Варианты XLSX требуют наличия пустого первого столбца или меньшего количества рабочих листов, в то время как другие примеры экспортируют XLSM, CSV, ODS и SpreadsheetML 2003."
---

Экспортируйте PDF в XLSX, XLSM, CSV, ODS или SpreadsheetML и настройте параметры листа и столбцов.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Преобразование PDF в XLSX

Выберите ExcelSaveOptions::ExcelFormat::XLSX.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::XLSX` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsx(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	document->Save(outputFile, options);
}
}
```

## Вставка пустого первого столбца

Установить значение InsertBlankColumnAtFirst в true для вывода XLSX.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::XLSX` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `InsertBlankColumnAtFirst` в значение `true` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxWithBlankColumn(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_InsertBlankColumnAtFirst(true);
	document->Save(outputFile, options);
}
}
```

## Минимизировать количество листов

Установить значение MinimizeTheNumberOfWorksheets в true для вывода XLSX. Пример запрашивает меньшее количество листов без ручного объединения содержимого листов.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::XLSX` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `MinimizeTheNumberOfWorksheets` в значение `true` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsxSingleWorksheet(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
	options->set_MinimizeTheNumberOfWorksheets(true);
	document->Save(outputFile, options);
}
}
```

## Преобразование PDF в формат XLSM

Выберите ExcelFormat::XLSM. В данном примере макросы VBA не добавляются.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::XLSM` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXlsm(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<ExcelSaveOptions>();
	options->set_Format(ExcelSaveOptions::ExcelFormat::XLSM);
	document->Save(outputFile, options);
}
}
```

## Преобразование PDF в формат CSV

Выберите ExcelFormat::CSV для сохранения табличного вывода.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::CSV` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToCsv(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::CSV);
		document->Save(outputFile, options);
	}
}
```

## Преобразование PDF в ODS

Выбрать ExcelFormat::ODS для вывода в формат OpenDocument электронных таблиц.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::ODS` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToOds(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::ODS);
		document->Save(outputFile, options);
	}
}
```

## Преобразование PDF в SpreadsheetML

Выбрать ExcelFormat::XMLSpreadSheet2003 для формата XML электронных таблиц.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в значение `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003` в[ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSpreadsheetMl(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<ExcelSaveOptions>();
		options->set_Format(ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003);
		document->Save(outputFile, options);
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
