---
title: "C++로 PDF를 다른 파일 형식으로 변환하기"
linktitle: "PDF를 다른 형식으로 변환하기"
type: docs
weight: 90
url: /ko/cpp/convert-pdf-to-other-formats/
description: "PDF를 EPUB, TeX, 텍스트, XPS, XML, Markdown 및 MobiXML로 내보내기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 다른 형식으로 내보내기"
Abstract: "형식별 저장 옵션이나 SaveFormat 값으로 PDF를 내보내기. 텍스트 예제는 페이지 1만 처리하며, XML 예제는 태그가 지정된 PDF 입력을 요구합니다."
---

PDF를 EPUB, TeX, 텍스트, XPS, XML, Markdown 및 MobiXML로 내보내기.

이 함수를 실행하기 전에 Aspose.PDF for C++ SDK를 구성하세요. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하며, 필요한 경우 먼저 출력 디렉터리를 생성하세요. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 전달되지 않습니다.

## PDF를 EPUB으로 변환

SDK의 기본 EPUB 내보내기 설정을 사용하여 SaveFormat::Epub을 사용합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 아래에 표시된 [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)를 선택하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 문서를 내보내세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## PDF를 TeX로 변환

TeXSaveOptions로 PDF를 저장합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/)를 생성하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하며, 출력 경로와 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## 첫 번째 페이지에서 텍스트를 내보냅니다

TextDevice를 사용하여 입력에서 페이지 1만 처리하여 출력 스트림으로 보냅니다. 입력은 최소한 한 페이지를 포함해야 하며, 이 예제는 후속 페이지에서 텍스트를 추출하지 않습니다.

1. 입력 PDF을(를) 열고 [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)을(를) 생성하세요.
1. 출력 FileStream을 생성 모드로 여세요.
1. Pages[1]과 스트림을 [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process()에 전달한 후 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## PDF을(를) XPS으로 변환합니다

저장 전에 XpsSaveOptions::UseEmbeddedTrueTypeFonts을 true로 설정합니다.

1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/)를 생성하세요.
1. [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/)에서 `UseEmbeddedTrueTypeFonts`를 `true`로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하되, 출력 경로 및 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## 태깅된 PDF를 XML로 변환합니다

태깅된 PDF 입력에 SaveFormat::Xml를 사용합니다. 이는 문서 내보내기 예제이며, OCR 워크플로우나 임의의 XML 스키마 매핑이 아닙니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 아래에 표시된 [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)를 선택하세요.
1. 문서를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 내보내세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## PDF를 Markdown으로 변환

MarkdownSaveOptions에서 ResourcesDirectoryName을 images로 설정하고 UseImageHtmlTag를 true로 설정합니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) 생성.
1. `ResourcesDirectoryName`를 [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) 내에서 `u"images"`(으)로 설정.
1. `UseImageHtmlTag`를 [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) 내에서 `true`(으)로 설정.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하며, 출력 경로 및 옵션을 전달.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## PDF를 MobiXML로 변환

SaveFormat::MobiXml을 사용하여 MobiXML 콘텐츠를 내보내기.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 열기.
1. 아래에 표시된 [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)를 선택하세요.
1. 문서를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 내보내세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
