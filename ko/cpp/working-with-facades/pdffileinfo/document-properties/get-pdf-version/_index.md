---
title: "C++에서 PDF 버전 가져오기"
linktitle: "PDF 버전 가져오기"
type: docs
weight: 20
url: /ko/cpp/get-pdf-version/
description: "Aspose.PDF의 PdfFileInfo 파사드를 사용하여 C++에서 PDF 버전 가져오기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 파사드를 사용하여 PDF 버전 가져오기"
Abstract: "PDF 버전 출력."
---

이 작업에 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 사용합니다. 아래 예제는 원본 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 버전 가져오기

PDF 버전을 출력합니다.

1. PDF 경로를 입력하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. [PdfFileInfo::GetPdfVersion()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpdfversion/)를 사용하여 PDF 버전을 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`로 facade를 닫으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPdfVersion(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << std::endl;
    std::cout << String(u"PDF Version: ") << pdfInfo->GetPdfVersion() << std::endl;
    pdfInfo->Close();
}
} // namespace Facades::Examples::PDF_FileInfo
```
