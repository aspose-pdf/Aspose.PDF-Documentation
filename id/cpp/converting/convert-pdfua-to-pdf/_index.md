---
title: Hapus informasi kepatuhan PDF/UA dalam C++
linktitle: Konversi PDF/UA ke PDF
type: docs
weight: 130
url: /id/cpp/convert-pdfua-to-pdf/
description: Hapus informasi kepatuhan PDF/UA dari dokumen yang sudah ada dan simpan hasilnya.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF/UA ke PDF Menggunakan C++
Abstract: Buka dokumen PDF/UA, hapus informasi kepatuhannya, dan simpan sebagai PDF. Operasi ini tidak secara otomatis menghapus semua tag dokumen.
---

Hapus informasi kepatuhan PDF/UA dari dokumen yang sudah ada dan simpan hasilnya.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Kirimkan berkas masukan yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori keluaran yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh yang independen, dan opsi-opsinya tidak diteruskan ke contoh lain.

## Menghapus informasi kepatuhan PDF/UA

Panggil RemovePdfUaCompliance() sebelum menyimpan. Menghapus informasi kepatuhan tidak serta-merta menghapus semua tag dokumen.

1. Buka dokumen PDF/UA masukan.
1. Panggil [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. Simpan hasil sebagai PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
