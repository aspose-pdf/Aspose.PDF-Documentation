---
title: "C++에서 PDF 메타데이터 설정"
linktitle: "PDF 메타데이터 설정"
type: docs
weight: 50
url: /ko/cpp/set-pdf-metadata/
description: "Aspose.PDF의 PdfFileInfo 파사드를 사용하여 C++에서 PDF 메타데이터 설정"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 파사드를 사용하여 PDF 메타데이터 설정"
Abstract: "표준 문서 정보 및 사용자 지정 CustomKey 값 설정"
---

이 작업에 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 메타데이터 설정

표준 문서 정보와 사용자 정의 CustomKey 값을 설정합니다.

1. 입력 PDF 경로를 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 주제(subject)를 설정하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 제목(title)을 설정하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 키워드(keywords)를 설정하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 생성자(creator)를 설정하세요.
1. [PdfFileInfo::SetMetaInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/setmetainfo/)를 사용하여 사용자 정의 메타데이터를 설정하세요.
1. 결과 PDF를 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`를 사용하여 저장하세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`를 사용하여 정면을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfMetadata(String inputFile, String outputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    pdfInfo->set_Subject(u"Aspose PDF for C++");
    pdfInfo->set_Title(u"Aspose PDF for C++");
    pdfInfo->set_Keywords(u"Aspose, PDF, C++");
    pdfInfo->set_Creator(u"Aspose Team");
    pdfInfo->SetMetaInfo(u"CustomKey", u"CustomValue");
    pdfInfo->Save(outputFile);
    pdfInfo->Close();
}
} // namespace Facades::Examples::PDF_FileInfo
```
