---
title: "C++에서 페이지 정보 가져오기"
linktitle: "페이지 정보 가져오기"
type: docs
weight: 10
url: /ko/cpp/get-page-info/
description: "Aspose.PDF의 PdfFileInfo 페이스드를 사용한 C++에서 페이지 정보 가져오기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 페이스드를 사용한 페이지 정보 가져오기"
Abstract: "페이지 1의 너비, 높이 및 회전 각도 인쇄하기."
---

이 작업에는 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 페이지 정보 가져오기

인쇄 페이지의 너비, 높이 및 회전 정보를 출력합니다.

1. 입력 경로 PDF를 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/)를 사용하여 페이지 너비를 읽으세요.
1. [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/)를 사용하여 페이지 높이를 읽으세요.
1. [PdfFileInfo::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagerotation/)를 사용하여 페이지 회전 정보를 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`를 사용하여 페이스드를 닫으세요.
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

void GetPageInformation(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << "Page Width: " << pdfInfo->GetPageWidth(1) << std::endl;
    std::cout << "Page Height: " << pdfInfo->GetPageHeight(1) << std::endl;
    std::cout << "Page Rotation: " << pdfInfo->GetPageRotation(1) << std::endl;
    pdfInfo->Close();
}
} // namespace  Facades::Examples::PDF_FileInfo
```
