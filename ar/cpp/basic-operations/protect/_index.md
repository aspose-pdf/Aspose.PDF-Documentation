---
title: تشفير وفك تشفير ملفات PDF بلغة C++
linktitle: تشفير وفك تشفير ملفات PDF
type: docs
weight: 70
url: /ar/cpp/protect-pdf-file/
description: تشفير وفك تشفير ملفات PDF في C++، تعيين الأذونات، تغيير كلمات المرور، والتحقق من حماية كلمة المرور.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إدارة تشفير PDF، الأذونات، وكلمات المرور في C++
Abstract: تعلم كيفية تشفير وفك تشفير ملفات PDF باستخدام Aspose.PDF for C++ وتكوين أذونات المستند. كما تُظهر الأمثلة تغيير كلمات مرور المستخدم والمالك، وفحص التشفير، واختبار كلمات المرور المرشحة.
---

إدارة تشفير PDF وكلمات المرور عبر [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) API.

يتم استخدام كلمة مرور المستخدم لفتح مستند محمي. تتحكم كلمة مرور المالك في الوصول إلى العمليات المقيدة. توضح ثوابت كلمة المرور النموذجية أدناه طريقة استخدام API؛ قم بتزويد قيم كلمات مرورك الخاصة لمستنداتك.

## تشفير PDF بصلاحيات مقيدة

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. منع جميع العمليات مع [DocumentPrivilege::get_ForbidAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. مكّن الوصول لقارئ الشاشة على [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/) كائن.
1. استدعِ [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) مع كلمات مرور المستخدم والمالك، الامتيازات، و [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) تعيين إلى AESx128.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## تشفير PDF مع السماح بجميع الأذونات

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. السماح بجميع العمليات باستخدام [DocumentPrivilege::get_AllowAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. استدعِ [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) مع كلمات مرور المستخدم والمالك، الامتيازات، و [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) تعيين إلى RC4x128.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## فك تشفير PDF

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام كلمة مرور المستخدم الخاصة به.
1. أزل التشفير باستخدام [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احفظ المستند غير المشفر باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## تغيير كلمات مرور المستخدم والمالك

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) باستخدام كلمة مرور المالك الحالية.
1. استدعِ [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع كلمة مرور المالك الحالية، كلمة مرور المستخدم الجديدة، وكلمة مرور المالك الجديدة.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## تحقق من التشفير واختبر كلمات المرور المرشحة

1. تحقق مما إذا كان الملف مشفرًا باستخدام [PdfFileInfo::get_IsEncrypted()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/get_isencrypted/).
1. أنشئ قائمة بكلمات المرور المرشحة.
1. لكل مرشح، افتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) داخل كتلة try.
1. اقرأ عدد الصفحات باستخدام [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. أبلغ عن المرشح بأنه صحيح إذا كان المستند يحتوي على صفحة واحدة على الأقل.
1. التقط [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) وأبلغ عن مرشح غير صحيح.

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
