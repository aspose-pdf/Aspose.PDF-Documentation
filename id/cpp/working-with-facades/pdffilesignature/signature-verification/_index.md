---
title: Verifikasi Tanda Tangan di C++
linktitle: Verifikasi Tanda Tangan
type: docs
weight: 90
url: /id/cpp/signature-verification/
description: Verifikasi Tanda Tangan di C++ menggunakan facades PdfFileSignature di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Verifikasi Tanda Tangan dengan Fasade PdfFileSignature
Abstract: Cetak hasil verifikasi tanda tangan pertama dan apakah tanda tangan tersebut mencakup seluruh dokumen.
---

Gunakan [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) untuk tugas ini. Contoh-contoh berikut mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Verifikasi tanda tangan PDF

Cetak hasil verifikasi tanda tangan pertama dan apakah tanda tangan tersebut mencakup seluruh dokumen.

1. Buat [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Baca pengenal tanda tangan menggunakan [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Verifikasi tanda tangan menggunakan [PdfFileSignature::VerifySignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/verifysignature/).
1. Periksa cakupan dokumen dengan [PdfFileSignature::CoversWholeDocument()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/coverswholedocument/).
1. Cetak hasil atau pesan diagnostik yang ditampilkan dalam contoh.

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
