---
title: استخراج معلومات توقيع PDF في C++
linktitle: استخراج معلومات التوقيع
type: docs
weight: 40
url: /ar/cpp/extract-image-and-signature-information/
description: قراءة تفاصيل خوارزمية التوقيع، استخراج شهادة أو صورة مظهر التوقيع، والتحقق من استخراج الشهادة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة تفاصيل توقيع PDF وتصدير موارد التوقيع في C++
Abstract: تعلم كيفية فحص معلومات التوقيع واستخراج الموارد من حقول توقيع PDF باستخدام Aspose.PDF for C++. تحفظ الأمثلة أول شهادة متاحة أو صورة المظهر وتظهر فحصًا منفصلًا لنجاح استخراج الشهادة.
---

## اطبع معلومات خوارزمية التوقيع

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. استدعِ [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. اطبع ToString() لكل كائن معلومات تم إرجاعه.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/SignatureAlgorithmInfo.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void GetSignaturesInfo(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureInfo : signature->GetSignaturesInfo()) {
            std::cout << signatureInfo->ToString() << std::endl;
        }
    }
}

} // namespace SecuringAndSigning
```

## حفظ شهادة من حقل التوقيع

يمكن للدالة أن تنتهي دون إنشاء ملف إذا لم يقدّم أي حقل شهادة. يحفظ النتيجة المتاحة الأولى فقط.

1. افتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع كلمة مرور المالك النموذجية.
1. مرّ على حقول النموذج واختيار [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) الكائنات.
1. استدعِ [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) وتخطي التدفقات الفارغة.
1. انسخ أول تدفق شهادة متاح إلى outputFile، أغلق الإخراج، ثم ارجع.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractCertificate(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto certificateStream = signatureField->ExtractCertificate();

				if (certificateStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				certificateStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigningExamples
```

## تحقق من استخراج الشهادة

يتلقى هذا المثال تدفق شهادة لكنه لا يكتبها إلى ملف.

1. افتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع كلمة مرور المالك النموذجية.
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. أحصِ أسماء التوقيع.
1. استدعِ [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) لكل اسم.
1. اطبع رسالة عندما ينجح الاستخراج.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void ExtractCertificateTryExtractCertificateMethod(System::String inputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));
		auto signature = MakeObject<PdfFileSignature>(document);

		for (const auto& signatureName : signature->GetSignatureNames(true)) {
			SharedPtr<System::IO::Stream> certificate;
			if (signature->TryExtractCertificate(signatureName, certificate)) {
				std::cout << "The certificate extraction succeeded" << std::endl;
			}
		}

	}

} // namespace SecuringAndSigning
```

## حفظ صورة مظهر التوقيع

صورة المظهر هي مورد بصري للتوقيع، ليست دليلًا على الصلاحية التشفيرية. لا يتم إنشاء ملف عندما لا يتم العثور على تدفق صورة مطابق.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على حقول النموذج واختيار [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) الكائنات.
1. استدعِ [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) بصيغة JPEG وتخطي التدفقات الفارغة.
1. انسخ أول تدفق صورة متاح إلى outputFile، أغلق الإخراج، ثم عُد.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractImagesFromSignatureField(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile);

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto imageStream = signatureField->ExtractImage(System::Drawing::Imaging::ImageFormat::get_Jpeg());

				if (imageStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				imageStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigning
```
