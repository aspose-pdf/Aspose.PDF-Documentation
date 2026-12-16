---
title: C++ で PDF のデジタル署名を検証する
linktitle: デジタル署名の検証
type: docs
weight: 30
url: /ja/cpp/verify-digital-signatures/
description: PDF の署名を検証し、証明書の検証結果を確認し、Aspose.PDF for C++ を使用して既知の署名侵害指標を検査します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF 署名、証明書、および署名カバレッジのチェック
Abstract: PDF 署名を Aspose.PDF for C++ で検証し、証明書の検証結果を検査する方法を学習します。サンプルには、公開証明書の検証、ECDSA チェック、および既知の署名侵害手法を検出するための検出器が含まれます。
---

## ファサードによって返された署名の検証

ループは、返された署名名が一切ないドキュメントを明示的に拒否しません。関数の完了のみでは、PDF に有効な署名が含まれていることを確立しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント用の[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. [GetSignatureNames(false)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). を列挙してください。
1. 返された名前ごとに [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) を呼び出してください。
1. 検証が false を返した場合、例外をスローします。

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

## 外部で署名されたPDFの検証

空の署名名コレクションは、検証呼び出しを引き起こしません。この例では、少なくとも1つの署名を明示的に要求していません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント用の[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. 列挙 [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. 返された名前ごとに[VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/)を呼び出してください。
1. false結果に対して例外をスローします。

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

## ECDSA署名の検証

提供されたREADMEによると、SDK 26.7.0はこの例においてアルゴリズム 1.2.840.10045.4.3.2 を拒否しました。これは、ローカルのドキュメントチェックの結果ではなく、ソース報告による互換性情報として扱ってください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント用の[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. [ContainsSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) を呼び出し、署名が存在しない場合は例外をスローします。
1. [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). を列挙してください。
1. [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) を呼び出し、false の結果に対して throw を実行してください。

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

## 証明書チェックで確認する

証明書チェーンと失効チェックにはネットワークアクセスが必要になることがあります。返された真偽値と検証ステータスの両方を確認してください。例外が発生せずに終了しても、それが成功した検証結果であるとは限りません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント用の [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) ファサードを作成してください。
1. 署名名を列挙してください。
1. Strict モード、自動メソッド、証明書連鎖チェック、および 20000 ミリ秒のタイムアウトを持つ [ValidationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationoptions/) を作成してください。
1. オプションと出力 [ValidationResult](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationresult/). を指定して [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) を呼び出してください。
1. 存在する場合に検証ステータスを表示し、検証ブール値も表示してください。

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

## 提供された公開証明書を使用して検証する

ドキュメントには、少なくとも1つの返された署名名が必要です。このオーバーロードは、提供された証明書を使用します。サンプルでは、前の例の厳格な検証オプションを設定しません。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント用に[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. 署名名インデックス0を選択してください。
1. 証明書ファイルを [X509Certificate2](https://reference.aspose.com/pdf/cpp/system.security.cryptography.x509certificates/x509certificate2/). に読み込んでください。
1. 選択した名前と証明書を使用して [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) を呼び出してください。
1. 返されたブール値を表示してください。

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

## 証明書を抽出してから検証する

抽出された証明書ストリームは VerifySignature() に渡されません。このサンプルでは、抽出後に署名名のみのオーバーロードを使用しており、抽出された証明書に対して独立して信頼を確立していません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメントのために[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. 署名名インデックス0を選択してください。
1. 抽出が成功した場合、[TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) を呼び出し、その成功メッセージを出力してください。
1. 選択された名前に対して [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) を呼び出すか、抽出に失敗した場合は false を出力してください。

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

## 既知の署名侵害インジケータの確認

検出器は、既知の侵害方法を確認します。検出された侵害がない結果は、未知の方法に対する保証ではありません。検出器の範囲については、APIリファレンスを参照してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [SignaturesCompromiseDetector](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/). を作成してください。
1. 出力 CompromiseCheckResult とともに [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) を呼び出してください。
1. [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) が検出された侵害を報告しないときに返してください。
1. それ以外の場合は、危殆化した署名名と署名カバレッジ分類を出力します。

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
