---
title: "C++에서 서명 추출"
linktitle: "서명 추출"
type: docs
weight: 50
url: /ko/cpp/signature-extraction/
description: "Aspose.PDF 내의 PdfFileSignature 페이스드를 사용한 C++에서의 서명 추출"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileSignature 페이스드를 사용한 서명 추출"
Abstract: "첫 번째 서명에 대한 인증서를 추출하여 outputFile로 복사합니다."
---

이 작업에는 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)을 사용하세요. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 서명 인증서 추출

첫 번째 서명에 대한 인증서를 추출하고 outputFile로 복사합니다.

1. [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/)를 사용하여 서명 식별자를 읽으세요.
1. [PdfFileSignature::ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/extractcertificate/)를 사용하여 인증서 스트림을 추출하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <system/collections/ilist.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractSignatureCertificate(String inputFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    auto inputStream = pdfSignature->ExtractCertificate(signatureName);
    auto outputStream = System::IO::File::Create(outputFile);

    inputStream->CopyTo(outputStream);
}
} // namespace Facades::Examples::PDF_FileSignature
```
