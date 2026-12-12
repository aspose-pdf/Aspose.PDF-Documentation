---
title: "Цифровая подпись файлов PDF на C++"
linktitle: "Цифровая подпись PDF"
type: docs
weight: 20
url: /ru/cpp/digitally-sign-pdf-file/
description: "Подпись файлов PDF с использованием PKCS#7 или отсоединенных подписей и настройка сервера меток времени с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Применение цифровых подписей и временных меток PDF с помощью C++"
Abstract: "Как подписать первую страницу PDF с использованием учетных данных PFX и Aspose.PDF for C++. Примеры охватывают цифровые подписи PKCS#7, отсоединенные подписи SHA-256, образец ECDSA и настройку временных меток."
---

## Подписание с использованием PKCS#7

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создание фасада [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Загрузите [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) из PFX-файла с образцом пароля 12345.
1. Вызовите [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) для страницы 1 с видимым прямоугольником подписи.
1. Сохраните подписанную версию PDF с помощью [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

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

## Подписать с помощью отделенной подписи SHA-256

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создание фасада [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Создайте [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) из пути к PFX и пароля с помощью [DigestHashAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/digesthashalgorithm/)::Sha256.
1. Вызовите [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) для страницы 1 с предоставленным видимым прямоугольником.
1. Сохраните подписанную версию PDF с помощью [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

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

## Пример подписи ECDSA

Предоставленный README-файл сообщает, что SDK 26.7.0 отклонил алгоритм 1.2.840.10045.2.1 при выполнении этого примера. Вызовы исходного кода сохранены; подтвердите поддержку в вашем SDK перед использованием данного рабочего процесса.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создание фасада [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Загрузите предоставленный PFX-файл ECDSA в [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) с использованием SHA-256.
1. Вызовите [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) для страницы 1.
1. Сохраните подписанную версию PDF с помощью [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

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

## Подписать с использованием сервера временных меток

При запуске этого примера происходит обращение к https://freetsa.org/tsr.. Требуется доступ в сеть и доступность службы временных меток; проверки генерации документации не обращаются к этой службе.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создание фасада [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для документа.
1. Создайте [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) подпись с использованием пути к файлу PFX и пароля.
1. Назначить [TimestampSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/timestampsettings/) с использованием URL-адреса тестового сервера и SHA-256.
1. Вызовите [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) для страницы 1 с указанными причиной, контактом, местоположением и прямоугольником.
1. Сохраните подписанную версию PDF с помощью [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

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
