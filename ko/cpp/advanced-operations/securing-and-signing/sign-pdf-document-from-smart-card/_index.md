---
title: "C++에서 로컬 인증서 및 스마트카드로 PDF 서명하기"
linktitle: "로컬 인증서 및 스마트카드"
type: docs
weight: 50
url: /ko/cpp/sign-pdf-document-from-smart-card/
description: "Aspose.PDF for C++에서 제공되는 로컬 인증서 헬퍼와 서명 필드 및 스마트카드 예제의 서명되지 않은 폴백 동작 검토하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 서명 예제에 인증서 선택 기능 통합하기"
Abstract: "Aspose.PDF for C++ 예제에서 선택된 인증서를 ExternalSignature를 통해 사용하는 방식 검토하기. 제공된 인증서 선택 헬퍼는 nullptr를 반환하므로, 인증서 선택 기능이 구현될 때까지 예제는 서명되지 않은 폴백 경로를 따릅니다."
---

## 인증서 선택 플레이스홀더

이는 인증서 저장소를 읽거나 스마트카드와 통신하는 구현이 아닌, 단순한 플레이스홀더입니다.

1. SecuringAndSigning 네임스페이스의 GetLocalCertificate() 메서드를 검사합니다.
1. 도우미가 nullptr를 반환하는 것을 관찰합니다.
1. 종속 예제가 PDF에 서명하기를 기대하기 전에, 애플리케이션 고유의 인증서 선택 구현을 제공합니다.

```cpp
namespace SecuringAndSigningExamples {

	// Placeholder retained from SecuringAndSigningExamples.getLocalCertificate.
	System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate2> GetLocalCertificate()
	{
		//// Sign with certificate selection in the windows certificate store
		//auto store = MakeObject<System::Security::Cryptography::X509Certificates::X509Store>(
		//	StoreLocation::CurrentUser);
		//store->Open(OpenFlags::ReadOnly);
		//auto sel = System::Security::Cryptography::X509Certificates::X509Certificate2UI::SelectFromCollection(store->get_Certificates(),
		//	nullptr, nullptr, X509SelectionFlag::SingleSelection);
		//return sel;
		throw System::NotImplementedException(u"GetLocalCertificate is not implemented. Please implement this function to retrieve a local certificate.");
	}

} // namespace SecuringAndSigningExamples
```

## 인증서 폴백(fallback)이 포함된 서명 필드를 생성합니다

함수 이름에도 불구하고, 이 샘플은 기존 서명 정보를 추출하는 것이 아니라 서명 필드를 생성합니다. 제공된 도우미를 사용하여 서명되지 않은 필드를 저장합니다.

1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. Aspose::Pdf::Rectangle를 사용하여 1페이지에 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)를 생성하세요.
1. GetLocalCertificate()를 호출하세요.
1. 인증서가 반환되지 않을 경우, 서명되지 않은 필드를 추가하고 PDF를 저장한 후 반환합니다.
1. 인증서가 존재할 경우, [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/)를 생성하고 해당 속성을 설정합니다.
1. 이름을 지정하고 필드를 추가한 후, 해당 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 메서드를 호출하고 PDF를 저장합니다.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void GetSignatureInfoUsingSignatureField(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		auto signatureField = MakeObject<SignatureField>(
			document->get_Pages()->idx_get(1),
			MakeObject<Rectangle>(100, 400, 110, 410, true));
		auto selectedCertificate = GetLocalCertificate();
		if (selectedCertificate == nullptr) {
			std::cout << "Local certificate was not found." << std::endl;
			document->get_Form()->Add(signatureField, 1);
			document->Save(outputFile);
			return;
		}

		auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
		externalSignature->set_Authority(u"Me");
		externalSignature->set_Reason(u"Reason");
		externalSignature->set_ContactInfo(u"Contact");
		signatureField->set_PartialName(u"sig1");
		document->get_Form()->Add(signatureField, 1);
		signatureField->Sign(externalSignature);
		document->Save(outputFile);
	}

} // namespace SecuringAndSigning
```

## 서명되지 않은 폴백(fallback)을 갖는 스마트카드 예제

제공된 코드는 스마트카드를 선택하거나 접근하지 않습니다. 서명된 출력을 기대하기 전에 인증서 선택을 구현하고 해당 개인 키 제공자를 사용 가능하게 하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서에 대한 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 페이스덱(facade)을 생성하세요.
1. GetLocalCertificate()를 호출하세요.
1. 헬퍼가 nullptr를 반환하면 메시지를 인쇄하고, 서명되지 않은 PDF를 저장한 후 반환합니다.
1. 인증서가 사용 가능할 때, [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/)를 생성합니다.
1. PNG 서명 외관을 설정하고, [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)를 호출한 후, [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)를 통해 저장하세요.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithSmartCard(System::String inputFile, System::String outputFile, System::String pngFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto pdfSignature = MakeObject<PdfFileSignature>(document);

        auto selectedCertificate = GetLocalCertificate();
        if (selectedCertificate == nullptr) {
            std::cout << "Local certificate was not found." << std::endl;
            document->Save(outputFile);
            return;
        }

        auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
        pdfSignature->set_SignatureAppearance(pngFile);
        pdfSignature->Sign(1, u"Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 200), externalSignature);
        pdfSignature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```
