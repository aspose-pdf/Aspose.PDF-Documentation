---
title: Mengonversi dan memvalidasi PDF/E dalam C++
linktitle: Mengonversi PDF menjadi PDF/E
type: docs
weight: 110
url: /id/cpp/convert-pdf-to-pdfe/
description: Mengonversi PDF menjadi PDF/E-1 dan memvalidasi dokumen berdasarkan standar PDF/E-1.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF ke PDF/E Menggunakan C++
Abstract: Mengonversi dokumen ke PDF/E-1 dengan laporan konversi. Memvalidasi PDF yang sudah ada terhadap PDF/E-1 dan mencetak hasil tanpa mengubahnya.
---

Mengonversi PDF menjadi PDF/E-1 dan memvalidasi dokumen berdasarkan standar PDF/E-1.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan berkas masukan yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori output yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh independen, dan opsi-opsinya tidak digunakan kembali pada contoh-contoh lain.

Contoh konversi menggunakan `ConvertErrorAction::Delete`, yang dapat menghapus elemen-elemen yang tidak dapat sesuai dengan standar yang dipilih. Tinjau log konversi dan validasi PDF yang tersimpan sebelum mengandalkan kepatuhannya. Contoh-contoh ini tidak memeriksa nilai kembali dari `Convert()`.

## Konversikan PDF menjadi PDF/E-1

Gunakan PdfFormat::PDF_E_1, tulis laporan konversi .log.xml, dan simpan PDF yang dihasilkan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tentukan jalur laporan `.log.xml` berdasarkan `outputFile`.
1. Konversikan ke `PdfFormat::PDF_E_1` menggunakan [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) dan `ConvertErrorAction::Delete`.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Validasi kepatuhan PDF/E-1

Panggil Validate() untuk PDF_E_1 dan cetak hasil Boolean-nya. outputFile menamai laporan validasi, bukan PDF yang telah dikonversi. Dokumen input tidak disimpan atau dimodifikasi.

1. Buka PDF input.
1. Panggil [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) dengan path laporan dan [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. Cetak apakah dokumen tersebut sesuai.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
