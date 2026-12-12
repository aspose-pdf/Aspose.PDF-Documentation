---
title: "C++에서 PDF/A을(를) 표준 PDF로 변환하기"
linktitle: "PDF/A을(를) PDF로 변환하기"
type: docs
weight: 120
url: /ko/cpp/convert-pdfa-to-pdf/
description: "C++에서 PDF/A 규정 준수 정보를 제거하고 Aspose.PDF를 사용하여 표준 PDF 문서 저장하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF/A 규정 준수 정보를 제거하고 일반 PDF 저장하기"
Abstract: "기존 PDF/A 문서를 열고 Aspose.PDF for C++를 사용하여 그 규정 준수 정보를 제거하는 방법을 알아보세요. 이 예제는 Document API를 사용하여 결과를 일반 PDF로 저장합니다."
---

Aspose.PDF for C++를 사용하여 기존 PDF/A 문서에서 PDF/A 규정 준수 정보를 제거하고 결과를 일반 PDF로 저장합니다. 아래 예제는 형식별 로드 옵션 대신 Document API를 사용합니다.

## PDF/A 규정 준수 정보 제거하기

PDF/A 문서를 열고 저장하기 전에 PDF/A 준수 정보를 제거합니다.

이 작업은 PDF/A 준수 정보를 제거합니다. 이 작업으로 문서를 다른 보존용 PDF 표준으로 변환하지는 않습니다.

1. 입력 PDF/A 파일을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/)를 호출하세요.
1. 출력 파일을 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
