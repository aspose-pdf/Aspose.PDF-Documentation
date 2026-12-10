---
title: توقيع ملفات PDF باستخدام الشهادات المحلية وبطاقات ذكية في C++
linktitle: الشهادات المحلية وبطاقات ذكية
type: docs
weight: 50
url: /ar/cpp/sign-pdf-document-from-smart-card/
description: راجع الأداة المساعدة الخاصة بالشهادة المحلية المزودة وسلوك التراجع غير الموقّع لأمثلة signature-field و smart-card في Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: دمج اختيار الشهادة في أمثلة توقيع PDF في C++
Abstract: راجع كيف ستستخدم العينات شهادةً مختارةً عبر ExternalSignature في Aspose.PDF for C++. تُعيد أداة اختيار الشهادة الموفَّرة nullptr، لذا تتبع الأمثلة مسارات fallback غير موقَّعة حتى يتم تنفيذ اختيار الشهادة.
---

## عنصر نائب لاختيار الشهادة

هذا عنصر نائب، وليس تنفيذًا يقرأ مخزن الشهادات أو يتواصل مع بطاقة ذكية.

1. افحص GetLocalCertificate() في مساحة الأسماء SecuringAndSigning.
1. لاحظ أن المساعد يعيد nullptr.
1. قدّم تنفيذًا لاختيار شهادة خاصًا بالتطبيق قبل توقع أن تقوم الأمثلة التابعة بتوقيع PDF.

```cpp
namespace SecuringAndSigningExamples {

	// Placeholder retained from SecuringAndSigningExamples.getLocalCertificate.
	System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate2> GetLocalCertificate()
	{
		//// Sign with certificate selection in the windows certificate store
		//auto store = MakeObject<System::Security::Cryptography::X509Certificates::X509Store>(
		//	StoreLocation::CurrentUser);
		//store->Open(OpenFlags::ReadOnly);
		//auto sel = System::Security::Cryptography::X509Certificates::X509Certificate2UI::SelectFromCollection(store->get_Certificates(),
		//	nullptr, nullptr, X509SelectionFlag::SingleSelection);
		//return sel;
		throw System::NotImplementedException(u"GetLocalCertificate is not implemented. Please implement this function to retrieve a local certificate.");
	}

} // namespace SecuringAndSigningExamples
```

## إنشاء حقل توقيع مع احتياطي شهادة

على الرغم من اسم الوظيفة، فإن هذا المثال يُنشئ حقل توقيع بدلاً من استخراج معلومات التوقيع الموجودة. باستخدام المساعد المرفق، يتم حفظ حقل غير موقع.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) في الصفحة 1 باستخدام Aspose::Pdf::Rectangle.
1. استدعِ GetLocalCertificate().
1. عند عدم إرجاع شهادة، أضف الحقل غير الموقع، احفظ ملف PDF، ثم أعد.
1. عند توفر شهادة، أنشئ [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) وقم بتكوين خصائصه.
1. سمّ وإضافة الحقل، استدعِه [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) طريقة، واحفظ ملف PDF.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void GetSignatureInfoUsingSignatureField(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		auto signatureField = MakeObject<SignatureField>(
			document->get_Pages()->idx_get(1),
			MakeObject<Rectangle>(100, 400, 110, 410, true));
		auto selectedCertificate = GetLocalCertificate();
		if (selectedCertificate == nullptr) {
			std::cout << "Local certificate was not found." << std::endl;
			document->get_Form()->Add(signatureField, 1);
			document->Save(outputFile);
			return;
		}

		auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
		externalSignature->set_Authority(u"Me");
		externalSignature->set_Reason(u"Reason");
		externalSignature->set_ContactInfo(u"Contact");
		signatureField->set_PartialName(u"sig1");
		document->get_Form()->Add(signatureField, 1);
		signatureField->Sign(externalSignature);
		document->Save(outputFile);
	}

} // namespace SecuringAndSigning
```

## مثال بطاقة ذكية مع بديل غير موقّع

الكود المزوَّد لا يختار أو يصل إلى بطاقة ذكية. قم بتنفيذ اختيار الشهادة وجعل موفر المفتاح الخاص متاحًا قبل توقع مخرجات موقَّعة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) واجهة للمستند.
1. استدعِ GetLocalCertificate().
1. عند إرجاع المساعد nullptr، اطبع رسالة، احفظ ملف PDF غير موقَّع، ثم عُد.
1. عند توفر شهادة، أنشئ [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/).
1. اضبط مظهر توقيع PNG، استدعِ [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)، واخفظ عبر [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithSmartCard(System::String inputFile, System::String outputFile, System::String pngFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto pdfSignature = MakeObject<PdfFileSignature>(document);

        auto selectedCertificate = GetLocalCertificate();
        if (selectedCertificate == nullptr) {
            std::cout << "Local certificate was not found." << std::endl;
            document->Save(outputFile);
            return;
        }

        auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
        pdfSignature->set_SignatureAppearance(pngFile);
        pdfSignature->Sign(1, u"Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 200), externalSignature);
        pdfSignature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```
