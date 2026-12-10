---
title: توقيع ملفات PDF رقمياً بلغة C++
linktitle: توقيع PDF رقمياً
type: docs
weight: 20
url: /ar/cpp/digitally-sign-pdf-file/
description: وقّع ملفات PDF باستخدام توقيعات PKCS#7 أو التواقيع المنفصلة وقم بإعداد خادم طابع زمني باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تطبيق توقيعات PDF الرقمية والطوابع الزمنية بلغة C++
Abstract: تعلم كيفية توقيع الصفحة الأولى من PDF باستخدام بيانات اعتماد PFX و Aspose.PDF for C++. تغطي الأمثلة PKCS#7، توقيعات SHA-256 المنفصلة، مثال ECDSA، وإعدادات الطابع الزمني.
---

## التوقيع باستخدام PKCS#7

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. حمّل [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) من ملف PFX باستخدام كلمة المرور النموذجية 12345.
1. استدعِ [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) للصفحة 1 مع مستطيل توقيع مرئي.
1. احفظ ملف PDF الموقع باستخدام [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void SignDocument(System::String inputFile, System::String outputFile, System::String pfxFile)
	{
			auto document = MakeObject<Document>(inputFile);
			auto signature = MakeObject<PdfFileSignature>(document);

			auto pkcs = MakeObject<PKCS7>(pfxFile, u"12345");
			signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
			signature->Save(outputFile);
	}

} // namespace SecuringAndSigningExamples
```

## التوقيع باستخدام توقيع SHA-256 منفصل

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. أنشئ [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) من مسار PFX وكلمة المرور مع [DigestHashAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/digesthashalgorithm/)::Sha256.
1. استدعِ [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) للصفحة 1 مع المستطيل الظاهر المقدم.
1. احفظ ملف PDF الموقع باستخدام [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignDocumentPkcs7Detached(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## عينة توقيع ECDSA

يُظهر ملف README المرفق أن SDK 26.7.0 رفض الخوارزمية 1.2.840.10045.2.1 عند تشغيل هذا المثال. تم الحفاظ على نداءات المصدر؛ تأكد من دعمها في SDK الخاص بك قبل استخدام سير العمل هذا.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. حمّل ملف ECDSA PFX المرفق إلى [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) مع SHA-256.
1. استدعِ [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) للصفحة 1.
1. احفظ ملف PDF الموقع باستخدام [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigning {

// Port of SecuringAndSigningExamples.signEcdsa.
void SignEcdsa(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## التوقيع باستخدام خادم طوابع زمنية

تشغيل هذا المثال يتصل https://freetsa.org/tsr. يتطلب الوصول إلى الشبكة وخدمة توقيت يمكن الوصول إليها؛ فحص توليد الوثائق لا يتواصل مع تلك الخدمة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. أنشئ [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) التوقيع باستخدام مسار ملف PFX وكلمة المرور.
1. عيّن [TimestampSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/timestampsettings/) باستخدام عنوان URL الخاص بالخادم التجريبي وخوارزمية SHA-256.
1. استدعِ [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) للصفحة 1 مع السبب والاتصال والموقع والمستطيل المحددين.
1. احفظ ملف PDF الموقع باستخدام [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TimestampSettings.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithTimeStampServer(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7>(pfxFile, password);
        pkcs->set_TimestampSettings(MakeObject<TimestampSettings>(u"https://freetsa.org/tsr", u"", DigestHashAlgorithm::Sha256));
        signature->Sign(1, u"Signature Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 100), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```
