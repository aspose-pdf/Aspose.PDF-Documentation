---
title: "C++에서 서명 검증"
linktitle: "서명 검증"
type: docs
weight: 90
url: /ko/cpp/signature-verification/
description: "Aspose.PDF 내 PdfFileSignature 파사드를 사용한 C++에서 서명 검증."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileSignature 파사드를 사용한 서명 검증"
Abstract: "첫 번째 서명의 검증 결과와 전체 문서를 포함하는지 여부를 출력합니다."
---

이 작업에 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)를 사용합니다. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## PDF 서명 검증

첫 번째 서명의 검증 결과와 문서 전체를 커버하는지 여부를 출력합니다.

1. [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/)를 사용하여 서명 식별자를 읽으세요.
1. [PdfFileSignature::VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/)를 사용하여 서명을 검증하세요.
1. [PdfFileSignature::CoversWholeDocument()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/coverswholedocument/)를 사용하여 문서 커버리지를 확인하세요.
1. 예제에 표시된 결과 또는 진단 메시지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <iostream>
#include <system/collections/ilist.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void VerifyPdfSignature(String inputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    std::cout << "Signature '" << signatureName->ToString()
              << "' is valid: " << pdfSignature->VerifySignature(signatureName) << std::endl;
    std::cout << "Signature covers whole document: " << pdfSignature->CoversWholeDocument(signatureName) << std::endl;
}
} // namespace Facades::Examples::PDF_FileSignature
```
