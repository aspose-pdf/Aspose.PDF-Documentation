---
title: "C++를 사용하여 OFD, EPS, PCL을 PDF로 변환"
linktitle: "OFD, EPS, PCL을 PDF로 변환"
type: docs
weight: 85
url: /ko/cpp/convert-additional-files-to-pdf/
description: "포맷별 옵션을 사용하여 OFD, EPS, PCL 파일을 로드하고 PDF로 저장"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 OFD, EPS, PCL을 PDF로 내보내기"
Abstract: "OFD 및 PCL 입력에는 전용 로드 옵션을, EPS에는 PostScript 로드 옵션을 사용합니다. PCL 예제는 PDF를 저장하기 전에 오류 억제를 활성화합니다."
---

포맷별 옵션을 사용하여 OFD, EPS, PCL 파일을 로드하고 PDF로 저장

이러한 기능을 실행하기 전에 Aspose.PDF for C++ SDK를 설정합니다. 기존 입력 파일 및 쓰기 가능한 대상 경로를 전달하고, 필요한 경우 먼저 출력 디렉터리를 생성합니다. 각 기능은 독립적인 예제이며, 해당 옵션은 다른 예제로 이전되지 않습니다.

텍스트, LaTeX, Markdown, PostScript, XPS 및 XSL-FO를 사용하는 XML의 경우, [다른 파일 형식을 PDF(으)로 변환하기](/pdf/ko/cpp/convert-other-files-to-pdf/)를 참조하십시오.

## OFD를 PDF(으)로 변환하기

OfdLoadOptions를 사용하여 OFD 문서를 로드합니다.

1. [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/) 생성하기.
1. 로드 옵션을 사용하여 `inputFile`를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 로드합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## EPS를 PDF(으)로 변환하기

PsLoadOptions를 사용하여 인코딩된 포스트스크립트 문서를 로드합니다.

1. [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)를 생성하세요.
1. 로드 옵션을 사용하여 `inputFile`를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)에 로드합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## PCL을 PDF로 변환

PCL 파일을 로드하기 전에 PclLoadOptions::SupressErrors를 true로 설정합니다. 제공된 예제는 PCL 변환 오류를 억제합니다.

1. [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/)를 생성하세요.
1. [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/)에서 `SupressErrors`를 `true`로 설정하세요.
1. 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)에 `inputFile`를 로드합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
