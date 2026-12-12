---
title: "C++에서 PDF 메타데이터 가져오기"
linktitle: "PDF 메타데이터 가져오기"
type: docs
weight: 20
url: /ko/cpp/get-pdf-metadata/
description: "Aspose.PDF 내의 PdfFileInfo 파사드를 사용하여 C++에서 PDF 메타데이터 가져오기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 파사드를 사용하여 PDF 메타데이터 가져오기"
Abstract: "문서 정보, 파일 상태 플래그 및 사용자 정의 검토자 메타데이터 값을 사용 가능한 경우 출력합니다."
---

이 작업에 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 메타데이터 가져오기

문서 정보, 파일 상태 플래그 및 사용자 정의 검토자 메타데이터 값을 가능한 경우 표시합니다.

1. 입력 PDF 경로를 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 주제(subject)를 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 제목(title)을 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 키워드(keywords)를 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 작성자(creator)를 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 생성일(creation date)을 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 수정일(mod date)을 읽으세요.
1. 읽기는 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 PDF 파일로 수행됩니다.
1. 읽기는 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 암호화되어 있습니다.
1. 읽기는 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 열기 비밀번호가 설정되어 있습니다.
1. 읽기: [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 편집 비밀번호가 설정되어 있습니다.
1. 읽기: [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 컬렉션이 설정되어 있습니다.
1. 읽기: [PdfFileInfo::GetMetaInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getmetainfo/)를 통해 사용자 정의 메타데이터가 설정되어 있습니다.
1. 읽기: [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`를 통해 페이스드를 닫으세요.
1. 읽기: 예제에 표시된 결과 또는 진단 메시지를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPdfMetadata(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << "Subject: " << pdfInfo->get_Subject() << std::endl;
    std::cout << "Title: " << pdfInfo->get_Title() << std::endl;
    std::cout << "Keywords: " << pdfInfo->get_Keywords() << std::endl;
    std::cout << "Creator: " << pdfInfo->get_Creator() << std::endl;
    std::cout << "Creation Date: " << pdfInfo->get_CreationDate() << std::endl;
    std::cout << "Modification Date: " << pdfInfo->get_ModDate() << std::endl;
    std::cout << "Is Valid PDF: " << pdfInfo->get_IsPdfFile() << std::endl;
    std::cout << "Is Encrypted: " << pdfInfo->get_IsEncrypted() << std::endl;
    std::cout << "Has Open Password: " << pdfInfo->get_HasOpenPassword() << std::endl;
    std::cout << "Has Edit Password: " << pdfInfo->get_HasEditPassword() << std::endl;
    std::cout << "Is Portfolio: " << pdfInfo->get_HasCollection() << std::endl;
    auto reviewer = pdfInfo->GetMetaInfo(u"Reviewer");
    std::cout << "Reviewer: " << (reviewer.IsNullOrEmpty() ? u"No Reviewer metadata found." : reviewer) << std::endl;
    pdfInfo->Close();
}
} // namespace  Facades::Examples::PDF_FileInfo
```
