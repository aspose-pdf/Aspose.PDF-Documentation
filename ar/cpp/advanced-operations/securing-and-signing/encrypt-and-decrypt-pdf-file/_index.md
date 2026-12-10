---
title: تشفير وفك تشفير ملفات PDF بلغة C++
linktitle: تشفير وفك تشفير PDF
type: docs
weight: 10
url: /ar/cpp/set-privileges-encrypt-and-decrypt-pdf-file/
description: قم بتعيين أذونات PDF، تشفير أو فك تشفير المستندات، تغيير كلمات المرور، واختبار مرشحات كلمة المرور المقدمة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إدارة كلمات مرور PDF، التشفير، والأذونات في C++
Abstract: تعلم كيفية تطبيق تشفير كلمة المرور وصلاحيات المستند باستخدام Aspose.PDF for C++. كما تقوم الأمثلة بإزالة التشفير وتغيير كلمات المرور واختبار قائمة ثابتة من كلمات المرور المرشحة.
---

## تشفير ملف PDF باستخدام كلمات المرور

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اختر [Permissions](https://reference.aspose.com/pdf/cpp/aspose.pdf/permissions/)::ExtractContent و [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)::AESx128.
1. استدعِ [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) مع كلمات المرور العينة للمستخدم والمالك.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## تعيين صلاحيات المستند

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ابدأ بـ [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)::get_ForbidAll().
1. مكّن AllowScreenReaders.
1. استدعِ [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) مع كلمات المرور والامتيازات وAESx128 وfalse لتشفير encryptMetadata.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## فك تشفير PDF

يجب أن تتطابق كلمة المرور الحرفية مع ملف PDF المدخل. يحدد System::String الصريح تحميلًا زائدًا لمُنشئ كلمة المرور.

1. افتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام كلمة المرور النموذجية المغلفة بـ System::String.
1. استدعِ [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/).
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## تغيير كلمات مرور المستخدم والمالك

1. افتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع كلمة مرور المالك الحالية.
1. استدعِ [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/changepasswords/) مع كلمة مرور المالك القديمة وكلمات مرور المستخدم والمالك الجديدة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## اختبر قائمة ثابتة من كلمات المرور

هذا المثال يسجل كلمات المرور المرشحة. معالج الاستثناءات الواسع النطاق يضع علامة على كل System::Exception تم التقاطه على أنه كلمة مرور غير صحيحة، حتى عندما تسبب خطأ آخر الفشل.

1. أنشئ [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/), اطبع IsEncrypted، وأغلق الواجهة.
1. مرّ على المرشحين لكلمة المرور المقدمة.
1. محاولة فتح الـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع كل مرشح.
1. اطبع كلمة المرور الناجحة وعدد الصفحات عندما تكون هناك صفحة واحدة على الأقل.
1. التقط System::Exception واستمر إلى المرشح التالي.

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

## تشفير كلمة المرور في عينة PubSecEncryption

على الرغم من اسمها، لا تقوم هذه الدالة بتشفير المفتاح العام. يتم طباعة معلمات الشهادة فقط؛ ولا تُستخدم لتشفير أو فك تشفير ملف PDF.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع البيانات الوصفية وصفحة نصية.
1. استدعِ [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) مع كلمات مرور المستخدم والمالك، أذونات طباعة المستند، والخوارزمية المقدمة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. أعد فتح الإخراج باستخدام كلمة مرور المستخدم واطبع بياناته التعريفية والنص المستخرج.
1. استدعِ [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/) و احفظ pubsec_decrypted_out.pdf.
1. اطبع أسماء ملفات الشهادة وكلمة المرور النموذجية.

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
