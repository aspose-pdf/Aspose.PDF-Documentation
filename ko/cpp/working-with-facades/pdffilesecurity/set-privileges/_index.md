---
title: "C++에서 기존 PDF 파일에 권한 설정하기"
linktitle: "기존 PDF 파일에 권한 설정하기"
type: docs
weight: 40
url: /ko/cpp/set-privileges/
description: "Aspose.PDF 내 PdfFileSecurity 페이스드를 사용하여 C++에서 기존 PDF 파일에 권한 설정하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileSecurity 페이스드를 사용하여 기존 PDF 파일에 권한 설정하기"
Abstract: "제공된 샘플 비밀번호를 사용하여 인쇄 허용 및 복사 금지 권한 설정하기. 비밀번호 인자 없는 오버로드를 이용해 인쇄 전용 권한 집합 설정하기. TrySetPrivilege 결과가 true인 경우에만 저장하고, 그렇지 않으면 진단 메시지를 인쇄합니다."
---

이 작업에는 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 사용하세요. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 비밀번호를 사용하여 PDF 권한 설정하기

공급된 샘플 비밀번호를 사용하여 인쇄 허용 및 복사 비활성화 설정하기.

1. [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)를 사용하여 권한 플래그 구성하기.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩하기.
1. [PdfFileSecurity::SetPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/setprivilege/)를 사용하여 문서 권한 적용하기.
1. PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`로 저장하기.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`로 파사드 닫기.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfPrivilegesWithPasswords(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    privilege->set_AllowCopy(false);
    fileSecurity->SetPrivilege(u"user_password", u"owner_password", privilege);
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## 비밀번호 없이 PDF 권한 설정하기

비밀번호 인수 없이 오버로드를 사용하여 인쇄 전용 권한 집합을 설정합니다.

1. [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)를 사용하여 권한 플래그를 구성하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와(과) 바인딩합니다.
1. [PdfFileSecurity::SetPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/setprivilege/)를 사용하여 문서 권한을 적용하세요.
1. 결과 PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`(으)로 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`(으)로Facade를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfPrivilegesWithoutPasswords(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    fileSecurity->SetPrivilege(privilege);
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## 예외 없이 PDF 권한을 설정해 봅니다

TrySetPrivilege를 확인하고, true를 반환할 때만 저장하며, 그렇지 않으면 진단 메시지를 인쇄합니다.

1. [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)를 사용하여 권한 플래그를 구성하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) 생성.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와(과) 바인딩합니다.
1. 권한 업데이트를 시도하고 [PdfFileSecurity::TrySetPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trysetprivilege/)의 결과를 확인합니다.
1. 연산이 성공한 후에만 PDF를 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`로 저장하세요.
1. [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`로 패사드를 닫으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TrySetPdfPrivilegesWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    if (fileSecurity->TrySetPrivilege(u"user_password", u"owner_password", privilege))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Setting privileges failed. Check passwords or document state." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
