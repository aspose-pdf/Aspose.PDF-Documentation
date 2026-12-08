---
title: "C++를 사용하여 PDF를 PowerPoint로 변환"
linktitle: "PDF를 PowerPoint로 변환"
type: docs
weight: 50
url: /ko/cpp/convert-pdf-to-powerpoint/
description: "기본 설정, 이미지 기반 슬라이드 또는 설정된 이미지 해상도를 사용하여 PDF를 PPTX로 내보내기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 PowerPoint로 내보내기"
Abstract: "PptxSaveOptions를 사용하여 PDF 콘텐츠를 PowerPoint로 내보내기. 기본 출력과 이미지 기반 슬라이드 및 별도 이미지 해상도 설정을 비교합니다."
---

기본 설정, 이미지 기반 슬라이드 또는 설정된 이미지 해상도를 사용하여 PDF를 PPTX로 내보내기

이러한 함수를 실행하기 전에 Aspose.PDF for C++ SDK를 구성합니다. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하며, 필요한 경우 먼저 출력 디렉터리를 생성합니다. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 전달되지 않습니다.

## PDF를 PPTX로 변환

PptxSaveOptions를 사용하여 문서 저장

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/) 생성
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장(출력 경로 및 옵션 전달)

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## 슬라이드를 이미지로 내보내기

SlidesAsImages를 true로 설정하여 슬라이드 콘텐츠를 이미지로 내보내기

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기
1. Create [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Set `SlidesAsImages` to `true` in [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Save the result with [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), passing the output path and options.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxSlidesAsImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_SlidesAsImages(true);
		document->Save(outputFile, options);
	}
}
```

## PPTX 이미지 해상도 설정

ImageResolution을 300으로 설정합니다. 이 변수는 SlidesAsImages를 활성화하지 않습니다.

1. 입력된 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/)를 생성하세요.
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/) 내에서 `ImageResolution`를 `300`로 설정하세요.
1. 결과를[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하며, 출력 경로와 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_ImageResolution(300);
		document->Save(outputFile, options);
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
