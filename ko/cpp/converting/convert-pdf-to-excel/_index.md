---
title: "PDF를 C++에서 스프레드시트로 변환"
linktitle: "PDF를 스프레드시트로 변환"
type: docs
weight: 20
url: /ko/cpp/convert-pdf-to-excel/
description: "PDF를 XLSX, XLSM, CSV, ODS 또는 SpreadsheetML로 내보내고 워크시트 및 열 옵션을 설정합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 스프레드시트로 내보내기"
Abstract: "ExcelSaveOptions를 사용하여 스프레드시트 출력 형식을 선택합니다. XLSX变体(request a blank first column or fewer worksheets)는 첫 번째 열을 공란으로 설정하거나 워크시트 수를 줄이도록 요청하며, 기타 예제는 XLSM, CSV, ODS 및 SpreadsheetML 2003를 내보냅니다."
---

PDF를 XLSX, XLSM, CSV, ODS 또는 SpreadsheetML로 내보내고 워크시트 및 열 옵션을 설정합니다.

이러한 함수를 실행하기 전에 Aspose.PDF for C++ SDK를 구성합니다. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하며, 먼저 필요한 모든 출력 디렉터리를 생성합니다. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 이전되지 않습니다.

## PDF를 XLSX로 변환하기

ExcelSaveOptions::ExcelFormat::XLSX를 선택하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 생성하기.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)에서 `Format`를 `ExcelSaveOptions::ExcelFormat::XLSX`로 설정하기.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하며, 출력 경로 및 옵션을 전달하세요.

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

## 빈 첫 번째 열 삽입하기

XLSX 출력에 대해 InsertBlankColumnAtFirst를 true로 설정하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 열기.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 생성하기.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 내에서 `Format`를 `ExcelSaveOptions::ExcelFormat::XLSX`(으)로 설정하기.
1. `InsertBlankColumnAtFirst`를 `true`로 설정합니다([ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 내).
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장합니다. 출력 경로와 옵션을 전달하세요.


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

## 워크시트 수 최소화

XLSX 출력 시 MinimizeTheNumberOfWorksheets를 true로 설정합니다. 예제는 워크시트 내용을 수동으로 병합하지 않고 더 적은 워크시트를 요청합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)를 생성하세요.
1. `Format`를 `ExcelSaveOptions::ExcelFormat::XLSX`로 설정합니다([ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 내).
1. `MinimizeTheNumberOfWorksheets`를 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)의 `true`로 설정하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하며, 출력 경로와 옵션을 전달하세요.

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

## , PDF를 XLSM으로 변환합니다

, ExcelFormat::XLSM을 선택합니다. 이 예제는 VBA 매크로를 추가하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)를 생성하세요.
1. `Format`를 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)의 `ExcelSaveOptions::ExcelFormat::XLSM`로 설정하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하며, 출력 경로와 옵션을 전달하세요.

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

## PDF를 CSV로 변환하기

타뷸러 출력을 저장하려면 ExcelFormat::CSV를 선택하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)를 생성하세요.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)에서 `Format`를 `ExcelSaveOptions::ExcelFormat::CSV`로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하며, 출력 경로 및 옵션을 전달하세요.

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

## PDF를 ODS로 변환

OpenDocument 스프레드시트 출력을 위해 ExcelFormat::ODS를 선택합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)를 생성하세요.
1. `Format`를 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 내의 `ExcelSaveOptions::ExcelFormat::ODS`로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하되, 출력 경로 및 옵션을 전달하세요.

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

## PDF를 SpreadsheetML로 변환합니다

XML 스프레드시트 형식으로 ExcelFormat::XMLSpreadSheet2003을 선택합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/)를 생성하세요.
1. `Format`를 [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) 내의 `ExcelSaveOptions::ExcelFormat::XMLSpreadSheet2003`로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하되, 출력 경로 및 옵션을 전달하세요.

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

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
