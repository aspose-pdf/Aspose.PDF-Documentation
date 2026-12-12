---
title: "Подпишите документы PDF на C++"
linktitle: "Подпишите документы PDF"
type: docs
weight: 10
url: /ru/cpp/pdf-signing/
description: "Подпишите документы PDF на C++ с использованием фасада PdfFileSignature в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Подпишите документы PDF с использованием фасада PdfFileSignature"
Abstract: "Установите сертификат и подпишите страницу 1 с подробной информацией об утверждении и установленным флагом видимости в значение false. Настройте объект сертификата PKCS7 и подпишите страницу 1 с установленным флагом видимости в значение false."
---

Для выполнения этой задачи используйте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Подписать PDF с использованием базовых параметров

Установить сертификат и подписать страницу 1 с указанием данных одобрения и флага видимости, установленного в значение false.

1. Создайте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите сертификат для подписания с использованием [PdfFileSignature::SetCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/setcertificate/).
1. Примените цифровую подпись с использованием [PdfFileSignature::Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/).
1. Сохраните полученный PDF с помощью [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SignPdfWithBasicParameters(String inputFile, String certificateFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    pdfSignature->SetCertificate(certificateFile, u"Aspose2021");
    pdfSignature->Sign(1, u"Document approval", u"qa@example.com", u"New York, USA", false,
                       System::Drawing::Rectangle(10, 10, 200, 60));
    pdfSignature->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileSignature
```

## Подписать PDF с использованием объекта сертификата

Настроить объект сертификата PKCS7 и подписать страницу 1 с флагом видимости, установленным в значение false.

1. Загрузка сертификата и настройка объекта подписи [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/).
1. Создайте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Примените цифровую подпись с использованием [PdfFileSignature::Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/).
1. Сохраните полученный PDF с помощью [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using PKCS7 = Aspose::Pdf::Forms::PKCS7;

void SignPdfWithCertificateObject(String inputFile, String certificateFile, String outputFile)
{
    auto certificateSignature = MakeObject<PKCS7>(certificateFile, u"Aspose2021");
    certificateSignature->set_Reason(u"Document approval");
    certificateSignature->set_ContactInfo(u"qa@example.com");
    certificateSignature->set_Location(u"New York, USA");
    certificateSignature->set_Authority(u"Aspose.PDF Example");

    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    pdfSignature->Sign(1, false, System::Drawing::Rectangle(10, 10, 200, 60), certificateSignature);
    pdfSignature->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileSignature
```
