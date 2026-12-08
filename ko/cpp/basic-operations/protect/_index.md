---
title: "C++에서 PDF 파일 암호화 및 복호화"
linktitle: "PDF 파일 암호화 및 복호화"
type: docs
weight: 70
url: /ko/cpp/protect-pdf-file/
description: "C++에서 PDF 암호화 및 복호화, 권한 설정, 비밀번호 변경, 비밀번호 보호 여부 확인"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 암호화, 권한 및 비밀번호 관리"
Abstract: "Aspose.PDF for C++를 사용해 PDF 파일을 암호화 및 복호화하는 방법, 그리고 문서 권한을 구성하는 방법 학습. 예제에서는 사용자 및 소유자 비밀번호를 변경하고, 암호화 상태를 검사하며, 후보 비밀번호를 테스트합니다."
---

[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) API를 통해 PDF 암호화 및 비밀번호를 관리합니다.

사용자 비밀번호는 보호된 문서를 여는 데 사용되며, 소유자 비밀번호는 제한된 작업에 대한 접근을 제어합니다. 아래 예제 비밀번호 상수는 API 사용법을 보여주며, 귀하의 문서에 적절한 비밀번호 값을 직접 지정해야 합니다.

## 제한된 권한으로 PDF를 암호화합니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [DocumentPrivilege::get_ForbidAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)와 관련된 모든 작업을 금지합니다.
1. [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/) 객체에 화면 판독기 접근 권한을 활성화합니다.
1. 사용자 및 소유자 비밀번호, 권한, 그리고 [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)를 AESx128로 설정하여 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void EncryptPassword(System::String path_infile, System::String path_outfile)
{
    const auto document = MakeObject<Document>(path_infile);

    auto documentPrivilege = DocumentPrivilege::get_ForbidAll();
    documentPrivilege->set_AllowScreenReaders(true);

    document->Encrypt(
        USER_PASSWORD,
        OWNER_PASSWORD,
        documentPrivilege,
        CryptoAlgorithm::AESx128,
        false);
    document->Save(path_outfile);
}
```

## 모든 권한이 허용된 상태에서 PDF를 암호화합니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [DocumentPrivilege::get_AllowAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)와 함께 모든 작업을 허용합니다.
1. 사용자 및 소유자 비밀번호, 권한, 그리고 [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)를 RC4x128로 설정하여 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void EncryptPdfFile(String path_infile, String path_outfile) {
	const String USER_PASSWORD(u"userpassword");
	const String OWNER_PASSWORD(u"ownerpassword");

    const auto document = MakeObject<Document>(path_infile);
    document->Encrypt(
        USER_PASSWORD,
        OWNER_PASSWORD,
        DocumentPrivilege::get_AllowAll(),
        CryptoAlgorithm::RC4x128,
        false);
    document->Save(path_outfile);
}
```

## PDF 복호화

1. 사용자 비밀번호를 사용하여 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 암호화 해제하기.
1. 암호화되지 않은 문서를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하기.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfFile(String path_infile, String path_outfile) {
    const auto document = MakeObject<Document>(path_infile, String(OWNER_PASSWORD));
    document->Decrypt();
    document->Save(path_outfile);
}
```

## 사용자 및 소유자 비밀번호 변경

1. 현재 소유자 비밀번호를 사용하여 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. 현재 소유자 비밀번호, 새 사용자 비밀번호 및 새 소유자 비밀번호를 사용하여 [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 호출하기.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 암호화를 확인하고 후보 암호를 테스트합니다

1. 파일이 [PdfFileInfo::get_IsEncrypted()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/get_isencrypted/)로 암호화되었는지 확인하세요.
1. 후보 암호 목록을 생성하세요.
1. 각 후보에 대해 try 블록 내부에서 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 엽니다.
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/)로 페이지 수를 읽으세요.
1. 문서에 페이지가 최소 하나 이상 포함되어 있으면 후보를 올바른 것으로 보고합니다.
1. [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/)를.catch하고 올바르지 않은 후보로 보고합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DetermineCorrectPasswordFromList(String path_infile) {
	const auto info = MakeObject<PdfFileInfo>(path_infile);

	std::cout << "File is password protected: " << info->get_IsEncrypted() << std::endl;

	auto passwords = MakeArray<String>({ u"test", u"test1", u"test2", USER_PASSWORD, OWNER_PASSWORD });
	for (auto& password : passwords) {
		try {
			const auto document = MakeObject<Document>(path_infile, password);

			int pageCount = document->get_Pages()->get_Count();
			if (pageCount > 0) {
				std::cout << "Password '" << password << "' is correct. Pages: " << pageCount << std::endl;
			}
		}
		catch (InvalidPasswordException ex) {
			std::cout << "Wrong password: " << password << std::endl;
		}
	}
}
```
