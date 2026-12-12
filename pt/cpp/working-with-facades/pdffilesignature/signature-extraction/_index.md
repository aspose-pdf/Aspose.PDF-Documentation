---
title: Extração de Assinatura em C++
linktitle: Extração de Assinatura
type: docs
weight: 50
url: /pt/cpp/signature-extraction/
description: Extração de Assinatura em C++ com a fachada PdfFileSignature no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extração de Assinatura com a Fachada PdfFileSignature
Abstract: Extraia o certificado para a primeira assinatura e copie-o para o arquivo de saída.
---

Utilize [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para esta tarefa. Os exemplos abaixo mantêm o código e as etapas de referência da API em C++ originais.

## Extrair certificado de assinatura

Extraia o certificado para a primeira assinatura e copie-o para o arquivo de saída.

1. Crie [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Leia identificadores de assinatura com [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Extraia o fluxo de certificado com [PdfFileSignature::ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/extractcertificate/).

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
