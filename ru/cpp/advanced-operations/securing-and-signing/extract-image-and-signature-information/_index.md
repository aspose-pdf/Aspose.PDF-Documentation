---
title: "Извлечение информации подписи PDF в C++"
linktitle: "Извлечение информации подписи"
type: docs
weight: 40
url: /ru/cpp/extract-image-and-signature-information/
description: "Прочитать детали алгоритма подписи, извлечь сертификат или изображение внешнего вида подписи и проверить извлечение сертификата с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прочитать детали подписи PDF и экспортировать ресурсы подписи в C++"
Abstract: "Узнайте, как проверять информацию подписи и извлекать ресурсы из полей подписи PDF с помощью Aspose.PDF for C++. Примеры сохраняют первый доступный сертификат или изображение внешнего вида и показывают отдельную проверку успешного извлечения сертификата."
---

## Вывод информации об алгоритме подписи

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Вызовите [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Выведите ToString() для каждого возвращённого объекта информации.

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

## Сохранение сертификата из поля подписи

Функция может завершиться без создания файла, если ни одно поле не предоставляет сертификат. Она сохраняет только первый доступный результат.

1. Откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с образцовым паролем владельца.
1. Итерируйте поля формы и выбирайте объекты [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/).
1. Вызовите [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) и пропустите нулевые потоки.
1. Скопируйте первый доступный поток сертификата в outputFile, закрыть вывод и вернуть.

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

## Проверка извлечения сертификата

Этот пример получает поток сертификата, но не записывает его в файл.

1. Откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с паролем владельца образца.
1. Создайте фасад [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Перечислить имена подписи.
1. Вызовите [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) для каждого имени.
1. Выведите сообщение, когда извлечение успешно.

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

## Сохранение изображения внешнего вида подписи

Внешний образ является ресурсом визуальной подписи, а не доказательством криптографической достоверности. Файл не создаётся, если не найден соответствующий поток изображения.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Итерируйте поля формы и выберите объекты [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/).
1. Вызовите [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) в формате JPEG и пропустите нулевые потоки.
1. Скопируйте первый доступный поток изображения в outputFile, закройте вывод и верните управление.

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
