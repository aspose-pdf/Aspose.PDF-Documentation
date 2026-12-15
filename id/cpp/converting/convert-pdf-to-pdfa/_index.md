---
title: Mengonversi PDF menjadi PDF/A dalam C++
linktitle: Mengonversi PDF menjadi PDF/A
type: docs
weight: 100
url: /id/cpp/convert-pdf-to-pdfa/
description: Mengonversi PDF menjadi PDF/A-1b, PDF/A-3a, atau PDF/A-4 dengan logging, substitusi font, lampiran, dan penandaaan otomatis.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF ke PDF/A Menggunakan C++
Abstract: Buat output PDF/A dengan laporan konversi dan opsional substitusi font, penyematan lampiran, atau penandaaan otomatis. Contoh terpisah memvalidasi PDF/A-1b tanpa menyimpan PDF hasil konversi.
---

Konversikan PDF ke PDF/A-1b, PDF/A-3a, atau PDF/A-4 dengan logging, substitusi font, lampiran, dan penandaan otomatis.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan berkas masukan yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori keluaran yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh independen, dan opsi-opsinya tidak diteruskan ke contoh lainnya.

Contoh konversi menggunakan `ConvertErrorAction::Delete`, yang dapat menghilangkan elemen-elemen yang tidak dapat dipatuhinya dalam standar yang dipilih. Tinjau log konversi dan validasi PDF yang disimpan sebelum mengandalkan kepatuhannya. Contoh-contoh tersebut tidak memeriksa nilai kembalian dari `Convert()`.

## Mengonversi PDF ke PDF/A-1b

Konversi ke PDF_A_1B dan tulis laporan konversi .log.xml di samping PDF output.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). input PDF.
1. Turunkan jalur laporan `.log.xml` dari `outputFile`.
1. Pilih `PdfFormat::PDF_A_1B` untuk [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) dan gunakan `ConvertErrorAction::Delete`.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Gantikan font yang hilang

Cobalah untuk menemukan AgencyFB. Jika tidak ditemukan, daftarkan SimpleFontSubstitution dari AgencyFB ke Arial sebelum mengonversi ke PDF/A-1b. Pastikan Arial telah terinstal.

1. Temukan AgencyFB dengan [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/). Jika tidak ditemukan, tambahkan [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) dari AgencyFB ke Arial.
1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Turunkan jalur laporan konversi dan pilih `PdfFormat::PDF_A_1B`.
1. Panggil [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) dengan format yang dipilih dan `ConvertErrorAction::Delete`.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Mengonversi PDF dengan lampiran

Buka attachmentFile, sisipkan dengan nama file asli dan deskripsi Image attachment, lalu ubah ke PDF_A_3A. Simpan stream lampiran hingga penyimpanan selesai.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF masukan.
1. Tentukan jalur laporan konversi dan buka `attachmentFile` sebagai stream yang dapat dibaca.
1. Buat [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dengan nama lampiran asli dan tambahkan ke [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/). dokumen.
1. Konversi ke `PdfFormat::PDF_A_3A` dengan [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Aktifkan penandaan otomatis

Konfigurasikan PdfFormatConversionOptions untuk PDF_A_1B, aktifkan AutoTaggingSettings, dan pilih HeadingRecognitionStrategy::Auto sebelum konversi.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) dengan path laporan, `PDF_A_1B`, dan `ConvertErrorAction::Delete`.
1. Buat [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), atur `EnableAutoTagging` ke `true`, dan pilih `HeadingRecognitionStrategy::Auto`.
1. Tetapkan pengaturan penandaan ke opsi konversi dan kirimkan opsi tersebut ke [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Konversikan PDF ke PDF/A-4

Konversi pertama ke PDF versi 2.0 dan kemudian ke PDF_A_4. Contoh menulis laporan .pdf20.log.xml dan .log.xml secara terpisah.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Turunkan jalur laporan `.pdf20.log.xml` dan `.log.xml` yang terpisah dari `outputFile`.
1. Panggil [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) untuk `PdfFormat::v_2_0`, lalu untuk `PdfFormat::PDF_A_4`, menggunakan `ConvertErrorAction::Delete` untuk kedua pemanggilan.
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

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Validasi kepatuhan PDF/A-1b

Panggil Validate() untuk PDF_A_1B dan cetak hasil Boolean-nya. Di sini outputFile adalah jalur laporan validasi, bukan berkas PDF; contoh ini tidak memodifikasi atau menyimpan PDF masukan.

1. Buka input PDF.
1. Panggil [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) dengan jalur laporan dan [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B.
1. Cetak apakah validasi berhasil.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
- [Hapus PDF/A Informasi Kepatuhan](/pdf/id/cpp/convert-pdfa-to-pdf/)
