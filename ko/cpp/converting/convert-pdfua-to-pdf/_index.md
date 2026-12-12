---
title: "C++에서 PDF/UA 규정 준수 정보 제거"
linktitle: "PDF/UA를 PDF로 변환"
type: docs
weight: 130
url: /ko/cpp/convert-pdfua-to-pdf/
description: "기존 문서에서 PDF/UA 규정 준수 정보 제거 후 결과 저장"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF/UA를 PDF로 내보내기"
Abstract: "PDF/UA 문서를 열고 그 규정 준수 정보를 제거한 뒤 PDF로 저장합니다. 이 작업은 문서의 모든 태그를 자동으로 제거하지는 않습니다."
---

기존 문서에서 PDF/UA 규정 준수 정보 제거 후 결과 저장

이 함수들을 실행하기 전에 Aspose.PDF for C++ SDK를 구성하세요. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하고, 필요한 경우 사전에 출력 디렉터리를 생성하세요. 각 함수는 독립적인 예제이며, 한 예제의 옵션은 다른 예제로 전달되지 않습니다.

## PDF/UA 준수 정보 제거

저장 전에 RemovePdfUaCompliance()를 호출하십시오. 준수 정보를 제거한다고 해서 모든 문서 태그가 자동으로 제거되는 것은 아닙니다.

1. 입력 PDF/UA 문서를 여세요.
1. [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/)를 호출하세요.
1. 결과를 PDF로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
