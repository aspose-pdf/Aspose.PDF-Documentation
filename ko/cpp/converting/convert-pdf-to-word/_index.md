---
title: "PDF를 C++에서 DOC 및 DOCX로 변환"
linktitle: "PDF를 Word로 변환"
type: docs
weight: 10
url: /ko/cpp/convert-pdf-to-word/
description: "PDF를 DOC 또는 DOCX로 내보내고 텍스트 인식, 줄 끝 처리, 글머리 기호 인식 및 이미지 해상도를 설정합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 Word로 내보내기"
Abstract: "DocSaveOptions를 사용하여 DOC 및 DOCX 파일 생성. 각각의 별도 예제는 향상된 흐름 인식, 줄 끝 리턴, 글머리 기호 인식 및 300 DPI 이미지 해상도를 설정합니다."
---

PDF를 DOC 또는 DOCX로 내보내고 텍스트 인식, 줄 끝 처리, 글머리 기호 인식 및 이미지 해상도를 설정합니다.

이러한 함수를 실행하기 전에 Aspose.PDF for C++ SDK를 구성합니다. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하며, 필요한 경우 먼저 출력 디렉터리를 생성합니다. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 전달되지 않습니다.

## PDF을(를) DOC로 변환

Word DOC 출력을 위해 DocSaveOptions::DocFormat::Doc을 선택합니다.

1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)을(를) 생성하세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `Format`을(를) `DocSaveOptions::DocFormat::Doc`(으)로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)으로 저장하며, 출력 경로 및 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDoc(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::Doc);
		document->Save(outputFile, options);
	}
}
```

## PDF을(를) DOCX로 변환

DOCX 출력을 위해 DocSaveOptions::DocFormat::DocX을 선택합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)를 생성하세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `Format`를 `DocSaveOptions::DocFormat::DocX`로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하며, 출력 경로 및 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		document->Save(outputFile, options);
	}
}
```

## 향상된 흐름 인식 사용

RecognitionMode::EnhancedFlow를 설정하여 변환기가 흐르는 텍스트를 재구성하는 방식을 구성합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)를 생성하세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 내에서 `Format`를 `DocSaveOptions::DocFormat::DocX`(으)로 설정하세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 내에서 `Mode`를 `DocSaveOptions::RecognitionMode::EnhancedFlow`(으)로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하되, 출력 경로 및 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxEnhancedFlow(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_Mode(DocSaveOptions::RecognitionMode::EnhancedFlow);
		document->Save(outputFile, options);
	}
}
```

## 줄 끝에 줄바꿈 추가

DOCX 내보내기 시 AddReturnToLineEnd를 true로 설정합니다.

1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)를 생성하세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 내에서 `Format`를 `DocSaveOptions::DocFormat::DocX`(으)로 설정하세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 내에서 `AddReturnToLineEnd`를 `true`(으)로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하되, 출력 경로 및 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithLineBreaks(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_AddReturnToLineEnd(true);
		document->Save(outputFile, options);
	}
}
```

## 글머리 기호 인식

DOCX 출력 시 글머리 기호 인식 활성화.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 생성.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `Format`를 `DocSaveOptions::DocFormat::DocX`(으)로 설정.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `RecognizeBullets`를 `true`(으)로 설정.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하고, 출력 경로 및 옵션을 전달.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithBullets(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_RecognizeBullets(true);
		document->Save(outputFile, options);
	}
}
```

## DOCX 이미지 해상도 설정

내보내는 이미지의 ImageResolutionX 및 ImageResolutionY를 300으로 설정.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 열기.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 생성.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `Format`를 `DocSaveOptions::DocFormat::DocX`(으)로 설정.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `ImageResolutionX`를 `300`(으)로 설정.
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)에서 `ImageResolutionY`를 `300`(으)로 설정.
1. 출력 경로 및 옵션을 전달하여 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_ImageResolutionX(300);
		options->set_ImageResolutionY(300);
		document->Save(outputFile, options);
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
