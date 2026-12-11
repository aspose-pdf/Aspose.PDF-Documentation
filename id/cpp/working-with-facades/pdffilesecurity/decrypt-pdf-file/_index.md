---
title: Dekripsi File PDF dalam C++
linktitle: Dekripsi File PDF
type: docs
weight: 20
url: /id/cpp/decrypt-pdf-file/
description: Dekripsi File PDF dalam C++ dengan fasad PdfFileSecurity di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dekripsi File PDF dengan Fasad PdfFileSecurity
Abstract: Dekripsi PDF menggunakan kata sandi pemilik dan simpan hasilnya. Gunakan TryDecryptFile dan hanya simpan jika hasilnya true; jika tidak, cetak pesan diagnostik.
---

Gunakan [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Dekripsi PDF dengan kata sandi pemilik

Dekripsi PDF menggunakan kata sandi pemilik dan simpan hasilnya.

1. Buat [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Dekripsi PDF yang terkait dengan [PdfFileSecurity::MfDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/mfdecryptfile/).
1. Simpan PDF hasil dengan [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`.
1. Tutup facade dengan [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfWithOwnerPassword(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    fileSecurity->MfDecryptFile(u"owner_password");
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## Coba dekripsi PDF tanpa pengecualian

Periksa TryDecryptFile dan simpan hanya jika mengembalikan nilai true; jika tidak, cetak diagnostik.

1. Buat [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Coba dekripsi dan periksa hasil dari [PdfFileSecurity::TryDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trydecryptfile/).
1. Simpan PDF dengan [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()` hanya setelah operasi berhasil.
1. Tutup facade dengan [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.
1. Cetak hasil atau pesan diagnostik yang ditampilkan dalam contoh tersebut.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryDecryptPdfWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    if (fileSecurity->TryDecryptFile(u"owner_password"))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Decryption failed. Check password or document security." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
