---
title: Verificar assinaturas digitais PDF em C++
linktitle: Verificar Assinaturas Digitais
type: docs
weight: 30
url: /pt/cpp/verify-digital-signatures/
description: Verificar assinaturas PDF, verificar os resultados da validação do certificado e inspecionar indicadores conhecidos de comprometimento de assinatura usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Verificar Assinaturas, Certificados e Cobertura de Assinatura PDF em C++
Abstract: Saiba como verificar assinaturas PDF com Aspose.PDF for C++ e inspecionar os resultados da validação do certificado. Os exemplos incluem verificação de certificado público, verificações ECDSA e um detector de métodos conhecidos de comprometimento de assinatura.
---

## Verificar assinaturas retornadas pela fachada

O loop não rejeita explicitamente um documento sem nomes de assinatura retornados. A conclusão da função por si só não estabelece que o PDF contenha uma assinatura válida.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Enumere [GetSignatureNames(false)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Chame [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) para cada nome retornado.
1. Lançar uma exceção quando a verificação retornar falso.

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

## Verificar um PDF assinado externamente

Uma coleção de nomes de assinatura vazia não causa chamadas de verificação. Este exemplo não exige explicitamente pelo menos uma assinatura.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Enumere [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Chame [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) para cada nome retornado.
1. Lançar uma exceção para um resultado falso.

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

## Verificar uma assinatura ECDSA

O README fornecido relata que o SDK 26.7.0 rejeitou o algoritmo 1.2.840.10045.4.3.2 neste exemplo. Considere isto como informação de compatibilidade reportada pela fonte, e não como um resultado de uma verificação local na documentação.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Chame [ContainsSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) e lance uma exceção quando nenhuma assinatura existir.
1. Enumere [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Chame [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) e lance uma exceção para um resultado falso.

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

## Verificar com verificações de certificado

As verificações da cadeia de certificados e de revogação podem exigir acesso à rede. Inspecione tanto o valor retornado (Boolean) quanto o status de validação; concluir sem uma exceção não é um resultado de verificação bem-sucedida.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma fachada [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Liste os nomes das assinaturas.
1. Crie [ValidationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationoptions/) com modo rigoroso, método automático, verificação de cadeia de certificados e tempo limite de 20.000 milissegundos.
1. Chame [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) com as opções e uma saída [ValidationResult](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationresult/).
1. Imprima o status da validação quando presente e o Booleano de verificação.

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

## Verificar usando um certificado público fornecido

O documento deve ter pelo menos um nome de assinatura retornado. Esta sobrecarga utiliza o certificado fornecido; o exemplo não configura as opções de validação estrita do exemplo anterior.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma facade [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Selecione o índice 0 do nome da assinatura.
1. Leia o arquivo de certificado em um [X509Certificate2](https://reference.aspose.com/pdf/cpp/system.security.cryptography.x509certificates/x509certificate2/).
1. Chame [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) com o nome selecionado e o certificado.
1. Imprima o valor Boolean retornado.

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

## Extrair um certificado e, em seguida, verifique

O fluxo de certificado extraído não é passado para VerifySignature(). Este exemplo utiliza a sobrecarga que aceita apenas o nome da assinatura após a extração e não estabelece, de forma independente, confiança no certificado extraído.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Selecione o índice 0 do nome da assinatura.
1. Chame [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) e imprima sua mensagem de sucesso quando a extração for bem-sucedida.
1. Chame [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) para o nome selecionado ou imprima false quando a extração falhar.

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

## Verificar indicadores conhecidos de comprometimento de assinatura

O detector verifica métodos conhecidos de comprometimento. Um resultado sem comprometimento detectado não garante a ausência de métodos desconhecidos; consulte a referência da API para o escopo do detector.

1. Abra a entrada PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [SignaturesCompromiseDetector](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/).
1. Chame [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) com um resultado de saída CompromiseCheckResult.
1. Retorne quando [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) relatar que nenhuma violação foi detectada.
1. Caso contrário, exiba os nomes das assinaturas comprometidas e a classificação de cobertura de assinaturas.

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
