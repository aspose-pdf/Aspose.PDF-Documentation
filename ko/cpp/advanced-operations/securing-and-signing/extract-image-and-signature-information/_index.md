---
title: "C++에서 PDF 서명 정보 추출"
linktitle: "서명 정보 추출"
type: docs
weight: 40
url: /ko/cpp/extract-image-and-signature-information/
description: "서명 알고리즘 세부 정보 읽기, 인증서 또는 서명 외관 이미지 추출 및 Aspose.PDF for C++를 사용한 인증서 추출 확인"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 서명 세부 정보 읽기 및 서명 리소스 내보내기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 서명 필드에서 서명 정보 검사 및 리소스 추출 방법 학습. 예제에서는 사용 가능한 첫 번째 인증서 또는 외관 이미지를 저장하고 별도로 인증서 추출 성공 여부를 확인하는 방법을 보여줍니다."
---

## 서명 알고리즘 정보 출력

1. 입력된 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기
1. 문서를 위한 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 페이스드를 생성하세요.
1. [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)를 호출하세요.
1. 반환된 각 정보 객체에 대해 ToString()을 인쇄합니다.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/SignatureAlgorithmInfo.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void GetSignaturesInfo(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureInfo : signature->GetSignaturesInfo()) {
            std::cout << signatureInfo->ToString() << std::endl;
        }
    }
}

} // namespace SecuringAndSigning
```

## 서명 필드에서 인증서를 저장합니다

필드 중 어느 것도 인증서를 제공하지 않을 경우 함수는 파일을 생성하지 않고 종료될 수 있습니다. 이 함수는 사용 가능한 첫 번째 결과만 저장합니다.

1. 표본 소유자 비밀번호로 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 여세요.
1. 폼 필드를 반복하며 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 객체를 선택하세요.
1. [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)를 호출하고 null 스트림을 건너뜁니다.
1. 첫 번째 사용 가능한 인증서 스트림을 outputFile로 복사하고, 출력을 닫은 후 반환합니다.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractCertificate(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto certificateStream = signatureField->ExtractCertificate();

				if (certificateStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				certificateStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigningExamples
```

## 인증서 추출 확인

이 샘플은 인증서 스트림을 수신하지만 파일에 기록하지 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 샘플 소유자 비밀번호로 여세요.
1. 문서에 대한 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 페이스드를 생성하세요.
1. 서명 이름을 열거하세요.
1. 각 이름에 대해 [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)를 호출하세요.
1. 추출이 성공할 때 메시지를 출력하세요.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void ExtractCertificateTryExtractCertificateMethod(System::String inputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));
		auto signature = MakeObject<PdfFileSignature>(document);

		for (const auto& signatureName : signature->GetSignatureNames(true)) {
			SharedPtr<System::IO::Stream> certificate;
			if (signature->TryExtractCertificate(signatureName, certificate)) {
				std::cout << "The certificate extraction succeeded" << std::endl;
			}
		}

	}

} // namespace SecuringAndSigning
```

## 서명 외형 이미지를 저장합니다

외형 이미지는 시각적 서명 리소스이지 암호화적 유효성의 증거가 아닙니다. 일치하는 이미지 스트림이 발견되지 않으면 파일이 생성되지 않습니다.

1. PDF 입력을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 양식 필드를 반복하면서 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 개체를 선택하세요.
1. JPEG 형식으로 [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)를 호출하고 null 스트림은 건너뜁니다.
1. 첫 번째 사용 가능한 이미지 스트림을 outputFile로 복사한 후 출력을 닫고 종료합니다.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractImagesFromSignatureField(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile);

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto imageStream = signatureField->ExtractImage(System::Drawing::Imaging::ImageFormat::get_Jpeg());

				if (imageStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				imageStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigning
```
