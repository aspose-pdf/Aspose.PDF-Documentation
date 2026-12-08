---
title: "C++에서 PDF 메타데이터 지우기"
linktitle: "PDF 메타데이터 지우기"
type: docs
weight: 10
url: /ko/cpp/clear-pdf-metadata/
description: "Aspose.PDF의 PdfFileInfo 페이스드를 사용하여 C++에서 PDF 메타데이터 지우기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 페이스드를 사용하여 PDF 메타데이터 지우기"
Abstract: "문서 정보 지우기, 출력 저장 후 PdfFileInfo 닫기."
---

이 작업에 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 메타데이터 지우기

문서 정보를 지우고, 출력을 저장한 후 PdfFileInfo를 종료합니다.

1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 PDF 경로로 생성하세요.
1. [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/)를 사용하여 문서 정보를 지웁니다.
1. 결과 PDF를 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`로 저장하세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`를 사용하여 페이스드를 종료합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ClearPdfMetadata(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->ClearInfo();
		pdfInfo->Save(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
