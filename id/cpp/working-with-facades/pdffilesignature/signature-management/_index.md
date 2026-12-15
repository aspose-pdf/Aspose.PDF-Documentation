---
title: Manajemen Tanda Tangan dalam C++
linktitle: Manajemen Tanda Tangan
type: docs
weight: 80
url: /id/cpp/signature-management/
description: Manajemen Tanda Tangan dalam C++ dengan fasad PdfFileSignature di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Manajemen Tanda Tangan dengan Fasad PdfFileSignature
Abstract: Hapus tanda tangan pertama dan simpan PDF yang telah dimodifikasi.
---

Gunakan [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ asli dan langkah-langkah Referensi API.

## Menghapus tanda tangan

Hapus tanda tangan pertama dan simpan PDF yang telah dimodifikasi.

1. Buat [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Ikatan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Baca pengenal tanda tangan dengan [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/).
1. Hapus tanda tangan yang dipilih dengan [PdfFileSignature::RemoveSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/removesignature/).
1. Simpan PDF hasil dengan [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`.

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
