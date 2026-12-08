---
title: "C++에서 PDF 파일의 암호 변경"
linktitle: "PDF 파일의 암호 변경"
type: docs
weight: 10
url: /ko/cpp/change-password/
description: "Aspose.PDF의 PdfFileSecurity 파사드를 사용하여 C++에서 PDF 파일의 암호 변경"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileSecurity 파사드를 사용하여 PDF 파일의 암호 변경"
Abstract: "기존 소유자 암호를 사용하여 두 암호 모두를 변경하고 x128 키 크기로 인쇄만 가능하도록 권한을 재설정합니다. 기존 소유자 암호를 사용하여 사용자 및 소유자 암호를 변경합니다. TryChangePassword를 확인하여 true를 반환할 경우에만 저장하고, 그렇지 않은 경우 진단 메시지를 출력합니다."
---

이 작업에 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## 암호 변경 및 보안 재설정

기존 소유자 암호를 사용하여 두 암호를 변경하고, x128 키 크기로 인쇄만 허용하도록 권한을 재설정합니다.

1. [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)를 사용하여 권한 플래그를 구성하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [PdfFileSecurity::ChangePassword()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/changepassword/)를 사용하여 사용자 및 소유자 암호와 보안 설정을 변경하세요.
1. 결과 PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`로 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`를 사용하여 외관을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/KeySize.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangePasswordAndResetSecurity(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    fileSecurity->ChangePassword(u"owner_password", u"new_user_password", u"new_owner_password", privilege,
                                 KeySize::x128);
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## 사용자 및 소유자 암호를 변경합니다

기존 소유자 암호를 사용하여 사용자 및 소유자 암호를 변경합니다.

1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [PdfFileSecurity::ChangePassword()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/changepassword/)를 사용하여 비밀번호 및 보안 설정을 변경하세요.
1. 결과 PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`로 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`로 파사드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeUserAndOwnerPassword(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    fileSecurity->ChangePassword(u"owner_password", u"new_user_password", u"new_owner_password");
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## 예외 없이 비밀번호 변경 시도

TryChangePassword를 확인하고, true를 반환할 경우에만 저장하세요. 그렇지 않으면 진단 메시지를 출력하세요.

1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩하세요.
1. 비밀번호 변경을 시도하고 [PdfFileSecurity::TryChangePassword()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trychangepassword/)의 결과를 확인합니다.
1. PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`와 함께 작업이 성공한 후에만 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`를 사용하여 파사드를 닫으세요.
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

void TryChangePasswordWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    if (fileSecurity->TryChangePassword(u"owner_password", u"new_user_password", u"new_owner_password"))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Password change failed. Check owner password or document security." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
