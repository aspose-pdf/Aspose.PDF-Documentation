---
title: "Проверка цифровых подписей PDF на C++"
linktitle: "Проверка цифровых подписей"
type: docs
weight: 30
url: /ru/cpp/verify-digital-signatures/
description: "Проверка подписей PDF, анализ результатов валидации сертификатов и проверка известных признаков компрометации подписей с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Проверка подписей PDF, сертификатов и охвата подписей в C++"
Abstract: "Узнайте, как проверять подписи PDF с помощью Aspose.PDF for C++ и анализировать результаты валидации сертификатов. Примеры включают проверку общедоступных сертификатов, проверку ECDSA и детектор известных методов компрометации подписей."
---

## Проверка подписей, возвращаемых фасадом

Цикл не отвергает явным образом документ без возвращенных имен подписей. Один лишь факт завершения функции не гарантирует, что PDF содержит действительную подпись.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Перечислите [GetSignatureNames(false)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Вызовите [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) для каждого возвращенного имени.
1. Вызовите исключение, если проверка возвращает false.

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

## Проверка подписи, выданной внешней стороной PDF

Пустая коллекция имен подписей не вызывает операции проверки. В данном примере явно не требуется наличие хотя бы одной подписи.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Перечислите [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Вызовите [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) для каждого возвращенного имени.
1. Вызовите исключение при результате false.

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

## Проверка подписи ECDSA

Предоставленный README-файл сообщает, что SDK версии 26.7.0 отклонил алгоритм 1.2.840.10045.4.3.2 в данном примере. Рассматривайте это как информацию о совместимости, сообщенную источником, а не как результат проверки локальной документации.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Вызовите [ContainsSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) и вызовите исключение, если подпись отсутствует.
1. Перечислите [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Вызовите [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) и вызовите исключение при отрицательном результате.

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

## Проверка подписи и сертификатов

Проверка цепочки сертификатов и отозванности может потребовать сетевого доступа. Проанализируйте и возвращаемое булево значение, и статус валидации; завершение без исключения не означает успешную проверку.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Перечислите имена подписей.
1. Создайте [ValidationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationoptions/) в строгом режиме, с автоматическим методом, проверкой цепочки сертификатов и таймаутом 20000 миллисекунд.
1. Вызовите [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) с параметрами и выходным [ValidationResult](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationresult/).
1. Выведите статус валидации (если он присутствует) и результат проверки (булево значение).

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

## Проверка с использованием предоставленного открытого сертификата

Документ должен содержать как минимум одно возвращённое имя подписи. Этот перегруженный метод использует предоставленный сертификат; в примере не настраиваются параметры строгой проверки, указанные в предыдущем примере.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Выберите индекс имени подписи 0.
1. Считайте файл сертификата в [X509Certificate2](https://reference.aspose.com/pdf/cpp/system.security.cryptography.x509certificates/x509certificate2/).
1. Вызовите [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) с выбранным именем и сертификатом.
1. Выведите возвращённое логическое значение.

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

## Извлечение сертификата, а затем выполните проверку

Извлечённый поток сертификата не передаётся в VerifySignature(). В данном примере после извлечения используется перегрузка, принимающая только имя подписи, и доверие к извлечённому сертификату не устанавливается независимо.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Выберите индекс имени подписи 0.
1. При успешном извлечении вызовите [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) и выведите сообщение об успехе.
1. Вызовите [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) для выбранного имени или выведите false, если извлечение не удалось.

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

## Проверка известных признаков компрометации подписи

Детектор проверяет известные методы компрометации. Результат без выявленных признаков компрометации не гарантирует отсутствие неизвестных методов; см. справочник по API для определения области действия детектора.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SignaturesCompromiseDetector](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/).
1. Вызовите [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) с выходным параметром CompromiseCheckResult.
1. Завершите выполнение при отсутствии выявленных компрометаций, сообщаемых [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/).
1. В противном случае выведите имена скомпрометированных подписей и классификацию охвата подписи.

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
