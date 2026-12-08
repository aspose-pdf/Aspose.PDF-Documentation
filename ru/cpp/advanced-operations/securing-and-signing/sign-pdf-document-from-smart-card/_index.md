---
title: "Подписывайте PDF-файлы с помощью локальных сертификатов и смарт‑карт в C++"
linktitle: "Локальные сертификаты и смарт‑карты"
type: docs
weight: 50
url: /ru/cpp/sign-pdf-document-from-smart-card/
description: "Обзор предоставленного вспомогательного модуля локального сертификата и поведения резервного пути без подписи для примеров поля подписи и смарт‑карты в Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Интегрировать выбор сертификата в примеры подписи PDF на C++"
Abstract: "Обзор того, как образцы использовали бы выбранный сертификат через ExternalSignature в Aspose.PDF for C++. Предоставленный вспомогательный модуль выбора сертификата возвращает nullptr, поэтому примеры используют свои резервные пути без подписи, пока выбор сертификата не будет реализован."
---

## Заполнитель выбора сертификата

Это заполнитель, а не реализация, читающая хранилище сертификатов или взаимодействующая со смарт‑картой.

1. Проверьте GetLocalCertificate() в пространстве имен SecuringAndSigning.
1. Заметьте, что вспомогательная функция возвращает nullptr.
1. Предоставьте реализацию выбора сертификата, специфичную для приложения, прежде чем ожидать, что зависимые примеры подпишут PDF.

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

## Создание поля подписи с резервным сертификатом

Несмотря на название функции, этот пример создает поле подписи, а не извлекает существующую информацию о подписи. С помощью предоставленного вспомогательного кода он сохраняет неподписанное поле.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) на странице 1, используя Aspose::Pdf::Rectangle.
1. Вызовите GetLocalCertificate().
1. Когда сертификат не возвращается, добавьте поле unsigned, сохраните PDF и верните.
1. Когда сертификат доступен, создайте [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) и настройте его свойства.
1. Укажите имя и добавьте поле, вызовите его метод [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) и сохраните PDF.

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

## Пример смарт‑карты с unsigned резервом

Предоставленный код не выбирает и не обращается к смарт‑карте. Реализуйте выбор сертификата и сделайте доступным поставщик закрытого ключа, прежде чем ожидать подписанный вывод.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Вызовите GetLocalCertificate().
1. Когда вспомогательная функция возвращает nullptr, выведите сообщение, сохраните беззнаковый PDF и вернитесь.
1. Когда сертификат доступен, создайте [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/).
1. Установите внешний вид подписи PNG, вызовите [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) и сохраните через [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).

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
