---
title: "C++에서 PDF 파일 복호화"
linktitle: "PDF 파일 복호화"
type: docs
weight: 20
url: /ko/cpp/decrypt-pdf-file/
description: "C++에서 PDF 파일을 Aspose.PDF의 PdfFileSecurity 파사드를 사용하여 복호화."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileSecurity 파사드를 사용하여 PDF 파일 복호화"
Abstract: "소유자 비밀번호를 사용하여 PDF 파일을 복호화하고 결과를 저장합니다. TryDecryptFile이 true를 반환할 경우에만 저장하고, 그렇지 않으면 진단 메시지를 출력합니다."
---

이 작업에 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 사용합니다. 아래 예제는 원본 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 소유자 비밀번호를 사용하여 PDF 파일 복호화

PDF를 소유자 비밀번호로 복호화하고 결과를 저장합니다.

1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 바인딩된 PDF를 [PdfFileSecurity::MfDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/mfdecryptfile/)로 복호화합니다.
1. PDF의 결과를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`를 사용하여 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`로 패사드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfWithOwnerPassword(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    fileSecurity->MfDecryptFile(u"owner_password");
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## 예외 없이 PDF 복호화 시도

TryDecryptFile을 확인하고, true를 반환할 경우에만 저장하며, 그렇지 않으면 진단 메시지를 출력합니다.

1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 복호화를 시도하고 [PdfFileSecurity::TryDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trydecryptfile/)의 결과를 확인합니다.
1. 연산이 성공한 후에만 PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`로 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`로 패사드를 닫으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryDecryptPdfWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    if (fileSecurity->TryDecryptFile(u"owner_password"))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Decryption failed. Check password or document security." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
