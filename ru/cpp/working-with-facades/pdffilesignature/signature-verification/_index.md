---
title: "Проверка подписи на C++"
linktitle: "Проверка подписи"
type: docs
weight: 90
url: /ru/cpp/signature-verification/
description: "Проверка подписи на C++ с использованием фасада PdfFileSignature в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Проверка подписи с использованием фасада PdfFileSignature"
Abstract: "Вывести результат проверки первой подписи и указать, охватывает ли она весь документ."
---

Для выполнения этой задачи используйте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Проверка подписи PDF

Вывести результат проверки первой подписи и указать, охватывает ли она весь документ.

1. Создайте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Считывание идентификаторов подписи с помощью [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Проверьте подпись с использованием [PdfFileSignature::VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/).
1. Проверьте охват документа с помощью [PdfFileSignature::CoversWholeDocument()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/coverswholedocument/).
1. Выведите результаты или диагностические сообщения, показанные в примере.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <iostream>
#include <system/collections/ilist.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void VerifyPdfSignature(String inputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    std::cout << "Signature '" << signatureName->ToString()
              << "' is valid: " << pdfSignature->VerifySignature(signatureName) << std::endl;
    std::cout << "Signature covers whole document: " << pdfSignature->CoversWholeDocument(signatureName) << std::endl;
}
} // namespace Facades::Examples::PDF_FileSignature
```
