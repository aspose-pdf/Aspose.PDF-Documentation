---
title: تحقق من التوقيعات الرقمية لملف PDF في C++
linktitle: تحقق من التوقيعات الرقمية
type: docs
weight: 30
url: /ar/cpp/verify-digital-signatures/
description: تحقق من توقيعات PDF، افحص نتائج التحقق من الشهادات، وتفحص مؤشرات إفساد التوقيع المعروفة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحقق من توقيعات PDF والشهادات وتغطية التوقيع في C++
Abstract: تعلم كيفية التحقق من توقيعات PDF باستخدام Aspose.PDF for C++ وفحص نتائج التحقق من الشهادة. تشمل الأمثلة التحقق من الشهادة العامة، وفحوصات ECDSA، وكاشف للطرق المعروفة لتقويض التوقيع.
---

## تحقق من التوقيعات التي تُعيدها الواجهة

الحلقة لا ترفض صراحةً مستندًا لا يحتوي على أسماء توقيع معادة. إكمال الدالة وحده لا يثبت أن ملف PDF يحتوي على توقيع صالح.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. عدّد [GetSignatureNames(false)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. استدعِ [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) لكل اسم تم إرجاعه.
1. ارمِ استثناءً عندما تعود عملية التحقق بالقيمة الخاطئة.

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

## تحقق من ملف PDF موقع خارجيًا

مجموعة أسماء التوقيع الفارغة لا تتسبب في أي نداءات للتحقق. هذا المثال لا يتطلب صراحةً وجود توقيع واحد على الأقل.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. عدّد [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. استدعِ [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) لكل اسم تم إرجاعه.
1. ارمِ استثناءً للنتيجة الخاطئة.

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

## تحقق من توقيع ECDSA

يُشير ملف README المرفق إلى أن SDK 26.7.0 رفض الخوارزمية 1.2.840.10045.4.3.2 في هذا المثال. يُرجى اعتبار ذلك معلومات توافق تم الإبلاغ عنها من المصدر بدلاً من نتيجة فحص توثيق محلي.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. استدعِ [ContainsSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) وإلقِ استثناءً عندما لا يكون هناك توقيع.
1. عدّد [GetSignatureNames(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. استدعِ [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) وترمي لنتيجة خاطئة.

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

## تحقق باستخدام فحوص الشهادات

قد تتطلب فحوصات سلسلة الشهادات وإلغاء التوثيق الوصول إلى الشبكة. تحقق من كل من القيمة البوليانية المرجعة وحالة التحقق؛ الانتهاء دون استثناء لا يعتبر نتيجة تحقق ناجحة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. أحصِ أسماء التوقيع.
1. أنشئ [ValidationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationoptions/) مع وضع الصرامة، طريقة تلقائية، فحص سلسلة الشهادات، ومهلة زمنية قدرها 20000 ملليثانية.
1. استدعِ [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) مع الخيارات ومخرجات [ValidationResult](https://reference.aspose.com/pdf/cpp/aspose.pdf.security/validationresult/).
1. اطبع حالة التحقق عند وجودها والقيمة المنطقية للتحقق.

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

## التحقق باستخدام شهادة عامة مُزودة

يجب أن يحتوي المستند على اسم توقيع واحد على الأقل تم إرجاعه. يستخدم هذا التحميل الزائد الشهادة المقدمة؛ لا يقوم العينة بإعداد خيارات التحقق الصارمة من المثال السابق.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. حدد فهرس اسم التوقيع 0.
1. اقرأ ملف الشهادة إلى [X509Certificate2](https://reference.aspose.com/pdf/cpp/system.security.cryptography.x509certificates/x509certificate2/).
1. استدعِ [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) مع الاسم والشهادة المحددين.
1. اطبع القيمة المنطقية المرتجعة.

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

## استخراج شهادة ثم التحقق

لم يتم تمرير تدفق الشهادة المستخرجة إلى VerifySignature(). يستخدم هذا المثال التحميل الزائد الذي يقتصر على اسم التوقيع بعد الاستخراج ولا يُنشئ ثقة مستقلة في الشهادة المستخرجة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. حدد فهرس اسم التوقيع 0.
1. استدعِ [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) وطبع رسالة النجاح عندما ينجح الاستخراج.
1. استدعِ [VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/) للإسم المحدد، أو اطبع false عندما يفشل الاستخراج.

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

## تحقق من مؤشرات اختراق التوقيع المعروفة

يتحقق الكاشف من طرق الاختراق المعروفة. ليست النتيجة التي لا تُظهر أي اختراق ضمانًا ضد الطرق غير المعروفة؛ راجع مرجع API لنطاق الكاشف.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [SignaturesCompromiseDetector](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/).
1. استدعِ [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) مع مُخرَج CompromiseCheckResult.
1. العودة عندما [Check()](https://reference.aspose.com/pdf/cpp/aspose.pdf/signaturescompromisedetector/) التقارير لا توجد اختراقات مكتشفة.
1. إلا، اطبع أسماء التوقيعات المخترقة وتصنيف تغطية التوقيع.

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
