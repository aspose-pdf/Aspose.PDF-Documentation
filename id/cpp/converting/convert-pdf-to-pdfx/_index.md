---
title: Konversi PDF ke PDF/X dalam C++
linktitle: Konversi PDF ke PDF/X
type: docs
weight: 115
url: /id/cpp/convert-pdf-to-pdfx/
description: Konversi PDF ke PDF/X-4 menggunakan opsi konversi, niat keluaran, dan profil ICC opsional.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF ke PDF/X Menggunakan C++
Abstract: Konfigurasikan konversi PDF/X-4 dengan niat keluaran FOGRA39. Contoh ini menggunakan profil ICC ketika file yang diharapkan berada di samping PDF masukan.
---

Konversi PDF ke PDF/X-4 menggunakan opsi konversi, niat keluaran, dan profil ICC opsional.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan file masukan yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori keluaran yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh yang independen, dan opsi-opsinya tidak berlanjut ke contoh lainnya.

Contoh konversi menggunakan `ConvertErrorAction::Delete`, yang dapat menghapus elemen-elemen yang tidak dapat sesuai dengan standar yang dipilih. Tinjau log konversi dan validasi PDF yang disimpan sebelum mengandalkan kepatuhannya. Contoh-contoh ini tidak memeriksa nilai kembalian dari `Convert()`.

## Konversikan PDF menjadi PDF/X-4

Konfigurasikan konversi PDF_X_4 dan niat keluaran FOGRA39. Jika ISOcoated_v2_eci.icc berada di samping PDF masukan, tetapkan sebagai profil ICC; jika tidak, contoh ini meninggalkan IccProfileFileName tidak ditetapkan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) dengan jalur laporan, `PDF_X_4`, dan `ConvertErrorAction::Delete`.
1. Jika `ISOcoated_v2_eci.icc` ada di sebelah file input, tetapkan path-nya ke `IccProfileFileName`.
1. Tetapkan `OutputIntent` ke [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/) baru yang diinisialisasi dengan `FOGRA39`.
1. Kirimkan opsi ke [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
