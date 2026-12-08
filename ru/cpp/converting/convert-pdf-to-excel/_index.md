---
title: "Преобразование PDF в электронные таблицы на C++"
linktitle: "Преобразование PDF в электронные таблицы"
type: docs
weight: 20
url: /ru/cpp/convert-pdf-to-excel/
description: "Экспортируйте PDF в форматы XLSX, XLSM, CSV, ODS или SpreadsheetML и настройте параметры рабочих листов и столбцов."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспортируйте PDF в электронные таблицы с использованием C++"
Abstract: "Выберите форматы выходных электронных таблиц с помощью ExcelSaveOptions. Варианты XLSX требуют пустого первого столбца или меньшего числа рабочих листов, в то время как другие примеры экспортируют XLSM, CSV, ODS и SpreadsheetML 2003."
---

Экспортируйте PDF в форматы XLSX, XLSM, CSV, ODS или SpreadsheetML и настройте параметры рабочих листов и столбцов.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Преобразование PDF в XLSX

Выберите ExcelSaveOptions::ExcelFormat::XLSX.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::XLSX` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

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

## Вставка пустой первой колонки

Установите InsertBlankColumnAtFirst в true для вывода в формате XLSX.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::XLSX` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `InsertBlankColumnAtFirst` в `true` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.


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

## Минимизируйте количество рабочих листов

Установите параметр MinimizeTheNumberOfWorksheets в true для вывода XLSX. Пример запрашивает меньшее количество рабочих листов без ручного объединения содержимого рабочих листов.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::XLSX` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `MinimizeTheNumberOfWorksheets` в `true` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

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

## Преобразование PDF в XLSM

Выберите ExcelFormat::XLSM. В этом примере не добавляются макросы VBA.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::XLSM` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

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

## Преобразование PDF в CSV

Выберите ExcelFormat::CSV для сохранения табличного вывода.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::CSV` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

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

Выбрать ExcelFormat::ODS для вывода в формате OpenDocument таблицы.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::ODS` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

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

Выбрать ExcelFormat::XMLSpreadSheet2003 для формата XML таблицы.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Установите `Format` в `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003` в [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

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

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
