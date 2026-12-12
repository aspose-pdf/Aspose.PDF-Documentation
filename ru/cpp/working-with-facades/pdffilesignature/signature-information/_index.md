---
title: "Сведения о подписи на C++"
linktitle: "Информация о подписи"
type: docs
weight: 60
url: /ru/cpp/signature-information/
description: "Информация о подписи в C++ с фасадом PdfFileSignature в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Информация о подписи с фасадом PdfFileSignature"
Abstract: "Перечислить имена подписей и вывести имя подписавшего, дату, причину и место первой подписи."
---

Для выполнения этой задачи используйте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Получение информации о подписи

Перечислить имена подписей и вывести имя подписавшего, дату, причину и место первой подписи.

1. Создайте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Считывание идентификаторов подписи с помощью [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Перечислить имена подписей с помощью [PdfFileSignature::GetSignNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignnames/).
1. Прочитайте имя подписавшего с помощью [PdfFileSignature::GetSignerName()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignername/).
1. Прочитайте дату подписания с помощью [PdfFileSignature::GetDateTime()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getdatetime/).
1. Считывание причины подписи с помощью [PdfFileSignature::GetReason()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getreason/).
1. Считывание места подписи с помощью [PdfFileSignature::GetLocation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getlocation/).
1. Выведите результаты или диагностические сообщения, показанные в примере.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <iostream>
#include <system/collections/ilist.h>
#include <system/date_time.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetSignatureInformation(String inputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    for (const auto &name : pdfSignature->GetSignNames())
        std::cout << "Signature Name: " << name << std::endl;
    std::cout << "Signer: " << pdfSignature->GetSignerName(signatureName) << std::endl;
    std::cout << "Date: " << pdfSignature->GetDateTime(signatureName).ToString() << std::endl;
    std::cout << "Reason: " << pdfSignature->GetReason(signatureName) << std::endl;
    std::cout << "Location: " << pdfSignature->GetLocation(signatureName) << std::endl;
}
} // namespace Facades::Examples::PDF_FileSignature
```
