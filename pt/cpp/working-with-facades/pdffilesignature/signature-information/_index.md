---
title: Informações de Assinatura em C++
linktitle: Informações de Assinatura
type: docs
weight: 60
url: /pt/cpp/signature-information/
description: Informações de Assinatura em C++ com a fachada PdfFileSignature no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Informações de Assinatura com a Fachada PdfFileSignature
Abstract: Listar nomes de assinatura e imprimir o signatário, data, motivo e local da primeira assinatura.
---

Utilize [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e as etapas da Referência da API.

## Obter informações de assinatura

Listar nomes de assinatura e imprimir o signatário, data, motivo e local da primeira assinatura.

1. Crie [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Leia identificadores de assinatura com [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Listar nomes de assinatura com [PdfFileSignature::GetSignNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignnames/).
1. Leia o nome do assinante com [PdfFileSignature::GetSignerName()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignername/).
1. Leia a data de assinatura com [PdfFileSignature::GetDateTime()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getdatetime/).
1. Leia o motivo da assinatura com [PdfFileSignature::GetReason()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getreason/).
1. Leia o local da assinatura com [PdfFileSignature::GetLocation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getlocation/).
1. Imprima os resultados ou mensagens de diagnóstico apresentados no exemplo.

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
