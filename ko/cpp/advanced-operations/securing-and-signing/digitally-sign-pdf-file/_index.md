---
title: "C++에서 PDF 파일에 디지털 서명하기"
linktitle: "PDF 디지털 서명"
type: docs
weight: 20
url: /ko/cpp/digitally-sign-pdf-file/
description: "PKCS#7 또는 분리형 서명을 사용하여 PDF 파일에 서명하고 Aspose.PDF for C++를 사용하여 타임스탬프 서버 구성하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 디지털 서명 및 타임스탬프 적용하기"
Abstract: "PFX 자격 증명과 Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에 서명하는 방법 배우기. 예제에는 PKCS#7, 분리형 SHA-256 서명, ECDSA 샘플, 및 타임스탬프 설정이 포함됩니다."
---

## PKCS#7으로 서명하기

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. 문서를 위한 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 페이크드(Facade)를 생성하세요.
1. 샘플 암호 12345를 사용하여 PFX 파일에서 [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/)를 로드합니다.
1. 표시 가능한 서명 사각형을 지정하여 페이지 1에 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)를 호출하세요.
1. 서명된 PDF를 [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/)를 사용하여 저장하세요.

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void SignDocument(System::String inputFile, System::String outputFile, System::String pfxFile)
	{
			auto document = MakeObject<Document>(inputFile);
			auto signature = MakeObject<PdfFileSignature>(document);

			auto pkcs = MakeObject<PKCS7>(pfxFile, u"12345");
			signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
			signature->Save(outputFile);
	}

} // namespace SecuringAndSigningExamples
```

## 분리형 SHA-256 서명으로 서명합니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열립니다.
1. 문서를 위한 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 페이크드(Facade)를 생성하세요.
1. PFX 경로와 암호를 사용하여 [DigestHashAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/digesthashalgorithm/)::Sha256로 [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/)를 생성하세요.
1. 페이지 1에 대한 전화는 공급된 가시 사각형과 함께 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)를 호출하세요.
1. 서명된 PDF를 [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/)로 저장하세요.

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignDocumentPkcs7Detached(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## ECDSA 서명 예제

제공된 README 파일에 따르면, SDK 26.7.0은 이 예제를 실행할 때 알고리즘 1.2.840.10045.2.1을 거부했습니다. 소스 코드 호출은 그대로 유지되었으므로, 이 워크플로우를 사용하기 전에 해당 SDK에서 이 기능을 지원하는지 확인해야 합니다.

1. 입력 파일 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서에 대한 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 패사드를 생성하세요.
1. 제공된 ECDSA PFX를 SHA-256을 사용하여 [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/)에 로드합니다.
1. 1페이지에 대해 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)를 호출하세요.
1. 서명된 PDF를 [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/)로 저장하세요.

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigning {

// Port of SecuringAndSigningExamples.signEcdsa.
void SignEcdsa(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## 타임스탬프 서버를 사용하여 서명합니다

이 예제를 실행하려면 https://freetsa.org/tsr.에 연결해야 하며, 네트워크 접근과 도달 가능한 타임스탬프 서비스가 필요합니다. 문서 생성 검사 과정에서는 해당 서비스에 연결하지 않습니다.

1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서용 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 페이스드(Facade)를 생성하세요.
1. PFX 경로와 비밀번호를 사용하여 [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) 서명을 생성하세요.
1. 샘플 서버 URL과 SHA-256을 사용하여 [TimestampSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/timestampsettings/)을 할당합니다.
1. 제공된 사유, 연락처, 위치 및 사각형 영역을 사용하여 1페이지에 대해 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)을 호출하세요.
1. 서명된 PDF을 [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/)로 저장하세요.

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TimestampSettings.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithTimeStampServer(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7>(pfxFile, password);
        pkcs->set_TimestampSettings(MakeObject<TimestampSettings>(u"https://freetsa.org/tsr", u"", DigestHashAlgorithm::Sha256));
        signature->Sign(1, u"Signature Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 100), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```
