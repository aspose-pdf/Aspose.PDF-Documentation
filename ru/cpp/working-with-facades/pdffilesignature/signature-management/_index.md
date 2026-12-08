---
title: "Управление подписями на C++"
linktitle: "Управление подписями"
type: docs
weight: 80
url: /ru/cpp/signature-management/
description: "Управление подписями на C++ с фасадом PdfFileSignature в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Управление подписями с фасадом PdfFileSignature"
Abstract: "Удалите первый подписанный документ и сохраните измененный PDF."
---

Использовать [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Удаление подписи

Удалите первый подписанный документ и сохраните измененный PDF.

1. Создайте [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Прочитайте идентификаторы подписи с [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Удалите выбранную подпись с помощью [PdfFileSignature::RemoveSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/removesignature/).
1. Сохраните полученный PDF с помощью [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <system/collections/ilist.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveSignature(String inputFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    pdfSignature->RemoveSignature(signatureName);
    pdfSignature->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileSignature
```
