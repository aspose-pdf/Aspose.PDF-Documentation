---
title: "Извлечение подписи на C++"
linktitle: "Извлечение подписи"
type: docs
weight: 50
url: /ru/cpp/signature-extraction/
description: "Извлечение подписи на C++ с использованием фасада PdfFileSignature в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Извлечение подписи с использованием фасада PdfFileSignature"
Abstract: "Извлечение сертификата для первой подписи и его копирование в outputFile."
---

Для выполнения этой задачи используйте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Извлечение сертификата подписи

Извлечение сертификата для первой подписи и его копирование в outputFile.

1. Создайте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Считывание идентификаторов подписи с помощью [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Извлечение потока сертификата с помощью [PdfFileSignature::ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/extractcertificate/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <system/collections/ilist.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractSignatureCertificate(String inputFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    auto inputStream = pdfSignature->ExtractCertificate(signatureName);
    auto outputStream = System::IO::File::Create(outputFile);

    inputStream->CopyTo(outputStream);
}
} // namespace Facades::Examples::PDF_FileSignature
```
