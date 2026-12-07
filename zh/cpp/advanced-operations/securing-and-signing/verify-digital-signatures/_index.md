---
title: 在 C++ 中验证 PDF 数字签名
linktitle: 验证数字签名
type: docs
weight: 30
url: /zh/cpp/verify-digital-signatures/
description: 使用 Aspose.PDF for C++ 验证 PDF 签名，检查证书验证结果，并检查已知的签名妥协指示因素。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中检查 PDF 签名、证书和签名覆盖率
Abstract: 了解如何使用 Aspose.PDF for C++ 验证 PDF 签名并检查证书验证结果。示例包括公钥证书验证、ECDSA 检查以及已知签名泄露方法的检测器。
---

## 验证外观返回的签名

循环并未明确拒绝没有返回签名名称的文档。仅仅函数完成并不能证明 PDF 包含有效的签名。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 外观。
1. 列举 [GetSignatureNames(false)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 对每个返回的名称调用 [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/)。
1. 当验证返回 false 时抛出异常。

```cpp
#include <stdexcept>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void Verify(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureName : signature->GetSignatureNames(false)) {
            if (!signature->VerifySignature(signatureName)) {
                throw std::runtime_error("Not verified");
            }
        }
    }
}

} // namespace SecuringAndSigning
```

## 验证外部签名的 PDF

空的签名名称集合不会导致任何验证调用。此示例并未明确要求至少一个签名。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 外观。
1. 列举 [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 对每个返回的名称调用 [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/)。
1. 对错误结果抛出异常。

```cpp
#include <stdexcept>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void VerifyExternalSignature(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto pdfSignature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureName : pdfSignature->GetSignatureNames(true)) {
            if (!pdfSignature->VerifySignature(signatureName)) {
                throw std::runtime_error("Not verified");
            }
        }
    }
}

} // namespace SecuringAndSigning
```

## 验证 ECDSA 签名

提供的 README 报告说 SDK 26.7.0 在此示例中拒绝了算法 1.2.840.10045.4.3.2。请将其视为源报告的兼容性信息，而不是本地文档检查的结果。

1. 打开输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 外观。
1. 调用 [ContainsSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)，在没有签名时抛出异常。
1. 枚举 [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 调用 [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) 并在结果为 false 时抛出。

```cpp
#include <stdexcept>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigning
{

    void VerifyEcdsa(System::String inputFile)
    {
        {
            auto document = MakeObject<Document>(inputFile);
            auto signature = MakeObject<PdfFileSignature>(document);

            if (!signature->ContainsSignature())
            {
                throw std::runtime_error("Not contains signature");
            }

            for (const auto &signatureName : signature->GetSignatureNames(true))
            {
                if (!signature->VerifySignature(signatureName))
                {
                    throw std::runtime_error("Not verified");
                }
            }
        }
    }

} // namespace SecuringAndSigning
```

## 使用证书检查进行验证

证书链和吊销检查可能需要网络访问。检查返回的布尔值和验证状态；完成而没有异常并不意味着验证成功。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 外观。
1. 枚举签名名称。
1. 创建 [ValidationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationoptions/)，使用严格模式、自动方法、证书链检查，并设置 20000 毫秒的超时时间。
1. 调用 [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/)，并使用选项生成输出 [ValidationResult](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationresult/)。
1. 在存在时打印验证状态和验证布尔值。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationMethod.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationMode.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationOptions.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationResult.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Security;

namespace SecuringAndSigningExamples {

void VerifySignatureWithCertificateCheck(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureName : signature->GetSignatureNames(true)) {
            auto options = MakeObject<ValidationOptions>();
            options->set_ValidationMode(ValidationMode::Strict);
            options->set_ValidationMethod(ValidationMethod::Auto);
            options->set_CheckCertificateChain(true);
            options->set_RequestTimeout(20000);
            SharedPtr<ValidationResult> validationResult;
            bool verified = signature->VerifySignature(signatureName, options, validationResult);
            if (validationResult != nullptr) {
                std::cout << "Certificate validation result: " << static_cast<int>(validationResult->get_Status()) << std::endl;
            }
            std::cout << "Is verified: " << verified << std::endl;
        }
    }
}

} // namespace SecuringAndSigning
```

## 使用提供的公共证书进行验证

文档必须至少包含一个返回的签名名称。此重载使用提供的证书；示例未配置前例中的严格验证选项。

1. 打开输入的 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 外观。
1. 选择 signature-name 索引 0。
1. 读取证书文件到 [X509Certificate2](https://reference.aspose.com/pdf/cpp/system.security.cryptography.x509certificates/x509certificate2/)。
1. 使用选定的名称和证书调用 [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/)。
1. 打印返回的布尔值。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace System::Security::Cryptography::X509Certificates;

namespace SecuringAndSigningExamples {

void VerifyWithPublicKeyCertificate(System::String certificate, System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto fileSign = MakeObject<PdfFileSignature>(document);

        auto signatureName = fileSign->GetSignatureNames(true)->idx_get(0);
        auto certificate2 =
        MakeObject<X509Certificate2>(
        System::IO::File::ReadAllBytes(certificate));
        std::cout << fileSign->VerifySignature(signatureName, certificate2) << std::endl;
    }
}

} // namespace SecuringAndSigning
```

## 提取证书，然后进行验证

提取的证书流未传递给 VerifySignature()。此示例在提取后使用仅签名名称的重载，并且未对提取的证书单独建立信任。

1. 将输入 PDF 打开为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 外观。
1. 选择 signature-name 索引 0。
1. 调用 [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 并在提取成功时打印其成功信息。
1. 调用 [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) 以获取选定的名称，或在提取失败时打印 false。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void VerifyWithPublicKeyCertificateFromSignature(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto fileSign = MakeObject<PdfFileSignature>(document);

        auto signatureName = fileSign->GetSignatureNames(true)->idx_get(0);
        SharedPtr<System::IO::Stream> certificate;
        if (fileSign->TryExtractCertificate(signatureName, certificate)) {
            std::cout << "The certificate extraction succeeded" << std::endl;
            std::cout << fileSign->VerifySignature(signatureName) << std::endl;
        } else {
            std::cout << false << std::endl;
        }
    }
}

} // namespace SecuringAndSigning
```

## 检查已知的签名妥协指示器

检测器检查已知的妥协方法。未检测到妥协的结果并不能保证对未知方法的防护；请参阅 API 参考文档了解检测器的范围。

1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [SignaturesCompromiseDetector](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/)。
1. 调用 [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/)，输出为 CompromiseCheckResult。
1. 当 [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) 报告未检测到妥协时返回。
1. 否则，打印受损的签名名称和签名覆盖分类。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/Security/Impl/Signatures/Sanitization/CompromiseCheckResult.h>
#include <Aspose.PDF.Cpp/Security/Impl/Signatures/Sanitization/SignaturesCompromiseDetector.h>
#include <Aspose.PDF.Cpp/Security/Impl/Signatures/Sanitization/SignaturesCoverage.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Signatures;

namespace SecuringAndSigningExamples {

    void Check(System::String inputFile)
    {

        auto document = MakeObject<Document>(inputFile);
        auto detector = MakeObject<SignaturesCompromiseDetector>(document);
        SharedPtr<CompromiseCheckResult> result;

        if (detector->Check(result)) {
            std::cout << "No signature compromise detected" << std::endl;
            return;
        }

        if (result->get_HasCompromisedSignatures()) {
            std::cout << "Count of compromised signatures: " << result->CompromisedSignatures->get_Count() << std::endl;
            for (const auto& signatureName : result->CompromisedSignatures) {
                std::cout << "Signature name: " << signatureName->FullName << std::endl;
            }
        }

        switch (result->get_SignaturesCoverage()) {
            case SignaturesCoverage::EntirelySigned:
                std::cout << "All signatures are covered" << std::endl;
                break;
            case SignaturesCoverage::PartiallySigned:
                std::cout << "Some signatures are covered" << std::endl;
                break;
            case SignaturesCoverage::Undefined:
            {
                std::cout << "Unknown or undefined signatures coverage" << std::endl;
                break;
            }
            default:
            {
                std::cout << "Unknown signatures coverage" << std::endl;
                break;
            }
        }
    }
} // namespace SecuringAndSigning
```
