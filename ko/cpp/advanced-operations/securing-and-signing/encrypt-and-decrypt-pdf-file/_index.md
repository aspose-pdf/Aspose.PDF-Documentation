---
title: "C++에서 PDF 파일 암호화 및 복호화"
linktitle: "PDF 암호화 및 복호화"
type: docs
weight: 10
url: /ko/cpp/set-privileges-encrypt-and-decrypt-pdf-file/
description: "PDF 권한 설정, 문서 암호화/복호화, 암호 변경, Aspose.PDF for C++를 사용한 제공된 암호 후보 테스트."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 암호, 암호화 및 권한 관리"
Abstract: "Aspose.PDF for C++를 사용하여 암호 암호화 및 문서 권한 적용 방법 학습. 예제는 또한 암호화 제거, 암호 변경 및 고정된 후보 암호 목록 테스트도 수행합니다."
---

## PDF를 암호로 암호화

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. [Permissions](https://reference.aspose.com/pdf/cpp/aspose.pdf/permissions/)::ExtractContent 및 [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)::AESx128를 선택하세요.
1. 샘플 사용자 및 소유자 비밀번호를 사용하여 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 PDF를 저장하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Permissions.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

	void EncryptPdfFile(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		document->Encrypt(u"user", u"owner", Permissions::ExtractContent, CryptoAlgorithm::AESx128);
		document->Save(outputFile);
	}

} // namespace SecuringAndSigning
```

## 문서 권한 설정

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)::get_ForbidAll()로 시작합니다.
1. AllowScreenReaders를 활성화합니다.
1. 비밀번호, 권한, AESx128 및 encryptMetadata에 대해 false를 사용하여 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)를 호출하세요.
1. PDF을(를) [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SetPrivilegesOnExistingPdfFile(System::String inputFile, System::String outputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);

        auto documentPrivilege = DocumentPrivilege::get_ForbidAll();
        documentPrivilege->set_AllowScreenReaders(true);
        document->Encrypt(u"user", u"owner", documentPrivilege, CryptoAlgorithm::AESx128, false);
        document->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## PDF 복호화

리터럴 비밀번호는 입력된 PDF와 일치해야 합니다. 명시적인 System::String은 비밀번호 생성자 오버로드를 선택합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 열려면 System::String으로 래핑된 샘플 비밀번호를 사용하세요.
1. [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/)를 호출하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

    void DecryptPdfFile(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile, String(u"password"));

        document->Decrypt();
        document->Save(outputFile);
    }

} //namespace SecuringAndSigning
```

## 사용자 및 소유자 비밀번호 변경

1. 기존 소유자 비밀번호로 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 여세요.
1. 이전 소유자 비밀번호와 새로운 사용자 및 소유자 비밀번호로 [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/changepasswords/)를 호출하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

    void ChangePassword(System::String inputFile, System::String outputFile)
    {

        auto document = MakeObject<Document>(inputFile, String(u"owner"));
        document->ChangePasswords(u"owner", u"newuser", u"newowner");
        document->Save(outputFile);
    }
} // namespace SecuringAndSigning
```

## 고정된 비밀번호 목록 테스트

이 샘플은 후보 비밀번호를 로그로 기록합니다. 이 샘플의 광범위한 예외 처리기는 System::Exception을 발생시킨 원인이 무엇이든 간에 모든 예외를 잘못된 비밀번호로 표시합니다.

1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하고, IsEncrypted를 출력한 후 패스파cade를 닫으세요.
1. 제공된 비밀번호 후보들을 반복합니다.
1. 각 후보 비밀번호를 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 열어보려 시도합니다.
1. 적어도 하나의 페이지를 사용할 수 있을 경우, 성공한 비밀번호와 페이지 수를 출력하세요.
1. System::Exception을キャ치하고 다음 후보로 넘어갑니다.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

    void DetermineCorrectPasswordFromArray(System::String inputFile)
    {
        auto pdfFileInfo = MakeObject<PdfFileInfo>(inputFile);
        {
            std::cout << "File is password protected " << pdfFileInfo->get_IsEncrypted() << std::endl;

            pdfFileInfo->Close();
        }

        const String passwords[] = { u"test", u"test1", u"test2", u"test3", u"sample" };

        for (const auto& password : passwords) {
            try {
                auto document = MakeObject<Document>(inputFile, password);

                if (document->get_Pages()->get_Count() > 0) {
                    std::cout << "Password = " << password << " is correct" << std::endl;
                    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
                    break;
                }
            }
            catch (const System::Exception&) {
                std::cout << "Password = " << password << " is not correct" << std::endl;
            }
        }
    }

} // namespace SecuringAndSigning
```

## PubSecEncryption 샘플에서의 비밀번호 암호화

이름과 달리, 이 함수는 공개키 암호화를 수행하지 않습니다. 인증서 매개변수는 단지 출력될 뿐이며, PDF의 암호화 또는 복호화에 사용되지 않습니다.

1. 메타데이터와 텍스트 페이지를 포함하는 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. 사용자 및 소유자 비밀번호, PrintDocument 권한 및 지정된 알고리즘을 사용하여 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)를 호출하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.
1. 사용자 비밀번호로 출력을 다시 열고 메타데이터와 추출된 텍스트를 인쇄하세요.
1. [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/)를 호출하고 pubsec_decrypted_out.pdf를 저장하세요.
1. 인증서 파일 이름과 샘플 비밀번호를 인쇄하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Permissions.h>
#include <Aspose.PDF.Cpp/Security/CertificateEncryptionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <iostream>
#include <system/collections/list.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace System::Collections::Generic;
using namespace System::Security::Cryptography::X509Certificates;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Security;
using namespace Aspose::Pdf::Text;

namespace SecuringAndSigningExamples {

void PubSecEncryption(CryptoAlgorithm cryptoAlgorithm, System::String publicCertificate, System::String inputPfx, System::String outputFile)
{
    const String pfxPassword = u"12345";
    auto publicCert = MakeObject<X509Certificate2>(System::IO::File::ReadAllBytes(publicCertificate));
    auto recipientCertificates = MakeObject<List<SharedPtr<X509Certificate2>>>();
    recipientCertificates->Add(publicCert);

    {
        auto document = MakeObject<Document>();

        document->get_Info()->set_Title(u"TestTitle");
        document->get_Info()->set_Author(u"TestAuthor");

        auto page = document->get_Pages()->Add();
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));

        document->Encrypt(Permissions::PrintDocument, cryptoAlgorithm, recipientCertificates);
        document->Save(outputFile);
    }

    {
        auto certOptions = MakeObject<CertificateEncryptionOptions>(publicCertificate, inputPfx, pfxPassword);
        auto document = MakeObject<Document>(outputFile, certOptions);

        std::cout << document->get_Info()->get_Title() << std::endl;
        std::cout << document->get_Info()->get_Author() << std::endl;

        auto textAbsorber = MakeObject<TextAbsorber>();
        document->get_Pages()->idx_get(1)->Accept(textAbsorber);
        std::cout << textAbsorber->get_Text() << std::endl;

        document->Save(System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"pubsec_decrypted_out.pdf"));
    }

    std::cout << "Used certificate files: "
              << System::IO::Path::GetFileName(publicCertificate)
              << ", " << System::IO::Path::GetFileName(inputPfx)
              << " with password " << pfxPassword << std::endl;
}

} // namespace SecuringAndSigningExamples
```
