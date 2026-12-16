---
title: Konversi GIF, CDR, dan EMF yang telah di-rasterisasi menjadi PDF menggunakan C++
linktitle: Konversi Gambar Tambahan ke PDF
type: docs
weight: 65
url: /id/cpp/convert-additional-images-to-pdf/
description: Buat PDF dari file GIF dan CDR, atau rasterisasi EMF ke PNG sebelum menempatkannya di halaman PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor GIF, CDR, dan EMF yang telah di-rasterisasi ke PDF Menggunakan C++
Abstract: Tempatkan GIF di dalam persegi panjang halaman tetap, muat CDR dengan opsi khusus, atau rasterisasi EMF ke aliran PNG sebelum membuat PDF. Contoh-contoh ini melengkapi panduan konversi gambar yang sudah ada.
---

Buat PDF dari file GIF dan CDR, atau rasterisasi EMF ke PNG sebelum menempatkannya di halaman PDF.

Konfigurasikan Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Berikan file input yang telah ada dan jalur tujuan yang dapat ditulis; buat direktori output yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh independen, dan opsi yang digunakan dalam satu contoh tidak dibawa ke contoh lainnya.

Untuk BMP, JPEG, PNG, penempatan EMF langsung, DICOM, TIFF, CGM, dan SVG, lihat [Konversi Gambar Menjadi PDF](/pdf/id/cpp/convert-images-format-to-pdf/).

## Mengonversi GIF menjadi PDF

Letakkan GIF pada satu halaman baru PDF di dalam persegi panjang tetap (0, 0, 595, 842). Contoh ini tidak mengulang kerangka animasi.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan satu halaman.
1. Panggil [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) dengan path input dan [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) yang mencakup (0, 0, 595, 842).
1. Simpan PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## Mengonversi CDR ke PDF

Muat file CorelDRAW dengan CdrLoadOptions dan simpan dokumen hasil sebagai PDF.

1. Buat [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).
1. Muat `inputFile` ke dalam [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan opsi muat.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Rasterisasi EMF sebelum membuat PDF

Render EMF melalui pustaka penggambaran C++, kodifikasi bitmap sebagai PNG dalam memori, dan tambahkan arus tersebut ke gambar PDF. Alur kerja ini merasterisasi sumber daripada mempertahankan konten vektor.

1. Muat EMF dengan System::Drawing::Image::FromFile() dan buat sebuah bitmap.
1. Simpan bitmap sebagai PNG ke dalam MemoryStream dan setel posisinya kembali ke nol.
1. Buat PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/),, tetapkan arus PNG dengan Image::set_ImageStream(), lalu tambahkan gambar ke halaman baru.
1. Simpan PDF saat arus gambar masih tersedia.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## Panduan konversi terkait

- Konversi [PDF ](/pdf/id/cpp/converting/)
