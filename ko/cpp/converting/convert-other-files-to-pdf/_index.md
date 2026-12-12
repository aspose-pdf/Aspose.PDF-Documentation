---
title: "C++에서 다른 파일 형식을 PDF로 변환"
linktitle: "다른 파일 형식을 PDF로 변환"
type: docs
weight: 80
url: /ko/cpp/convert-other-files-to-pdf/
description: "XSL-FO 스타일시트를 사용하여 텍스트, LaTeX, Markdown, PostScript, XPS, XML를 PDF로Aspose.PDF for C++를 사용해 변환합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 텍스트, LaTeX, Markdown, XPS에서 PDF 생성"
Abstract: "일반 또는 사전 서식이 적용된 텍스트, LaTeX, Markdown, PostScript, XPS, XML에서 Aspose.PDF for C++를 사용해 PDF를 생성하는 방법을 배웁니다. 이 예제에는 페이지 나누기, 사용자 정의 PostScript 글꼴 폴더, XSL-FO 스타일시트를 사용한 XML 변환 등이 포함됩니다."
---

Aspose.PDF for C++를 사용하여 텍스트, 마크업, 페이지 설명 형식에서 PDF 문서를 생성합니다. LaTeX, Markdown, PostScript, XPS, XML에 대한 형식별 로드 옵션을 XSL-FO 스타일시트와 함께 사용하거나, 텍스트 파일에서 PDF 단락을 빌드할 수 있습니다.

## 일반 텍스트를 PDF로 변환

전체 텍스트 파일을 읽어 그 내용을 PDF 텍스트 조각에 배치합니다.

1. System::IO::File::ReadAllText()를 사용하여 입력 파일을 읽으세요.
1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을 생성하고 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 페이지를 추가하세요.
1. 텍스트를 포함하는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 생성하세요.
1. 조각을 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## 서식이 지정된 텍스트(페이지 나누기 포함)를 변환합니다

고정폭 글꼴과 명시적인 양식-피드 마커를 사용하여 텍스트 파일을 줄 단위로 처리합니다.

Courier New가 사용 가능하도록 합니다. 폼 피드로 시작하는 줄은 페이지 분리 기호로 처리되며, 해당 줄에 있는 기타 텍스트는 추가되지 않습니다. 이러한 기호에서 페이지 수가 이미 3을 초과한 경우 처리가 중단됩니다.

1. System::IO::File::ReadAllLines()를 사용하여 입력 파일을 읽으세요.
1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 페이지를 추가하세요.
1. [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/)를 통해 왼쪽 및 오른쪽 여백을 설정하고 12포인트 Courier New 글꼴을 구성하세요.
1. 줄을 반복하면서 선행되는 형태-피드(form-feed) 문자가 있는지 확인하세요.
1. 형태-피드 마커가 발견되면 페이지를 추가하고 형식을 다시 적용합니다. 단, 소스의 페이지 수 제한(guard)에 따릅니다.
1. 기타 줄의 경우 페이지에 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 추가합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## LaTeX를 PDF로 변환합니다

LaTeX 소스를 형식별 옵션과 함께 로드한 후 PDF로 저장합니다.

1. [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/)를 생성하세요.
1. 입력 파일 경로와 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Markdown을 PDF로 변환합니다

Markdown 소스를 포맷별 옵션으로 로드한 후 PDF로 저장합니다.

1. [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/)를 생성하세요.
1. 입력 파일 경로와 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## PostScript를 PDF로 변환하기

PostScript 소스를 포맷별 옵션과 함께 로드한 후 PDF로 저장하기.

1. [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/) 생성하기.
1. 입력 파일 경로 및 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## 사용자 정의 폰트 폴더로 PostScript를 변환합니다

PostScript 파일을 로드할 때 폰트 검색 폴더를 지정합니다.

샘플 Windows 폴더 경로를 시스템에서 사용 가능한 디렉터리로 대체합니다. 소스 파일 이름 및 함수는 제공된 예제의 오타인 "avdanced"를 그대로 유지합니다.

1. [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)를 생성하세요.
1. 폰트 폴더 경로를 포함하는 배열을 생성하세요.
1. 배열을 FontsFolders에 할당합니다.
1. 입력 경로 및 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## XPS를 PDF로 변환합니다

XPS 소스를 형식별 옵션으로 로드한 후 PDF로 저장합니다.

1. [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/)를 생성하세요.
1. 입력 파일 경로 및 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## XSL-FO 스타일시트를 사용하여 XML 변환 {#convert-xml-with-an-xsl-fo-stylesheet}

XslFoLoadOptions를 통해 동반하는 XSLT 스타일시트로 XML 로드

XML 및 해당하는 XSLT 파일을 모두 제공합니다. 경로 치환 시 소문자 .xml을 기대하며, 구문 분석 오류는 즉시 예외를 발생시키도록 구성되어 있습니다.

1. 입력 경로의 .xml을 .xslt로 바꿔 스타일시트 경로를 도출합니다.
1. 스타일시트 경로를 사용하여 [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/)를 생성하세요.
1. ParsingErrorsHandlingType을 ThrowExceptionImmediately로 설정하세요.
1. XML 경로와 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
