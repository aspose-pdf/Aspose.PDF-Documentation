---
title: "C++에서 페이지 오프셋 가져오기"
linktitle: "페이지 오프셋 가져오기"
type: docs
weight: 20
url: /ko/cpp/get-page-offset/
description: "Aspose.PDF의 PdfFileInfo 파사드를 사용하여 C++에서 페이지 오프셋 가져오기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 파사드를 사용한 페이지 오프셋 가져오기"
Abstract: "페이지 1의 X 및 Y 오프셋을 인치 단위로 인쇄하기."
---

이 작업에는 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 페이지 오프셋 가져오기

인쇄 페이지의 X 및 Y 오프셋을 인치 단위로 표시합니다.

1. 입력 PDF 경로를 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. [PdfFileInfo::GetPageXOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagexoffset/)를 사용하여 X 오프셋을 읽으세요.
1. [PdfFileInfo::GetPageYOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageyoffset/)를 사용하여 Y 오프셋을 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`로 페이스드를 닫으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void GetPageOffsets(String inputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		std::cout << "Page X Offset: " << (pdfInfo->GetPageXOffset(1) / 72.0) << " inches" << std::endl;
		std::cout << "Page Y Offset: " << (pdfInfo->GetPageYOffset(1) / 72.0) << " inches" << std::endl;
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
