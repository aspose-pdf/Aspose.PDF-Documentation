---
title: "将 PDF 转换为 C++ 中的电子表格"
linktitle: "将 PDF 转换为电子表格"
type: docs
weight: 20
url: /zh/cpp/convert-pdf-to-excel/
description: "导出 PDF 到 XLSX、XLSM、CSV、ODS 或 SpreadsheetML，并配置工作表和列选项。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 PDF 导出为电子表格"
Abstract: "使用 ExcelSaveOptions 选择电子表格输出格式。XLSX 变体要求第一个工作表为空白列或工作表数量较少，而其他示例则导出 XLSM、CSV、ODS 和 SpreadsheetML 2003。"
---

导出 PDF 到 XLSX、XLSM、CSV、ODS 或 SpreadsheetML，并配置工作表和列选项。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

## 将 PDF 转换为 XLSX

选择 ExcelSaveOptions::ExcelFormat::XLSX。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::XLSX`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 插入一个空白的首列

对于 XLSX 输出，将 InsertBlankColumnAtFirst 设置为 true。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::XLSX`。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `InsertBlankColumnAtFirst` 设置为 `true`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。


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

## 最小化工作表数量

对于 XLSX 输出，将 MinimizeTheNumberOfWorksheets 设置为 true。该示例请求更少的工作表，而无需手动合并工作表内容。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::XLSX`。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `MinimizeTheNumberOfWorksheets` 设置为 `true`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 将 PDF 转换为 XLSM

选择 ExcelFormat::XLSM。此示例未添加 VBA 宏。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::XLSM`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 将 PDF 转换为 CSV

选择 ExcelFormat::CSV 以保存表格输出。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::CSV`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 将 PDF 转换为 ODS

选择 ExcelFormat::ODS 用于 OpenDocument 电子表格输出。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::ODS`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 将 PDF 转换为 SpreadsheetML

选择 ExcelFormat::XMLSpreadSheet2003 用于 XML 电子表格格式。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)。
1. 在 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 中将 `Format` 设置为 `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
