---
title: Konversi PDF ke citra dalam C++
linktitle: Konversi PDF ke Citra
type: docs
weight: 40
url: /id/cpp/convert-pdf-to-images/
description: Render halaman PDF sebagai citra BMP, GIF, JPEG, PNG, atau TIFF multi-halaman, serta ekspor berkas SVG.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF ke Citra Menggunakan C++
Abstract: Render setiap halaman PDF ke berkas citra vektor berurutan pada resolusi 300 DPI atau buat satu berkas TIFF multi-halaman. Contoh tambahan mengonfigurasi font cadangan PNG dan mengekspor SVG tanpa kompresi ZIP.
---

Render halaman PDF sebagai citra BMP, GIF, JPEG, PNG, atau TIFF multi-halaman, serta ekspor berkas SVG.

Konfigurasikan Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan berkas masukan yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori keluaran yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh independen, dan opsi-opsi yang digunakan dalam contoh tersebut tidak akan dipindahkan ke contoh lainnya.

## Merender setiap halaman PDF sebagai BMP

Render semua halaman pada 300 DPI menggunakan BmpDevice. Setiap nama file menambahkan nomor halaman berbasis satu dan .bmp ke outputFile; berikan awalan seperti output/page- alih-alih nama file gambar lengkap.

1. Buka PDF dan ambil koleksi Halamannya.
1. Buat perangkat gambar dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Lakukan iterasi dari halaman 1 hingga jumlah halaman dan buat FileStream terpisah untuk setiap file keluaran bernomor.
1. Panggil metode Process() perangkat untuk halaman saat ini, lalu tutup aliran keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Merender setiap halaman PDF sebagai GIF

Render all pages at 300 DPI using GifDevice. Each filename appends the one-based page number and .gif to outputFile; pass a prefix such as output/page- instead of a complete image filename.

1. Buka PDF dan ambil koleksi Halamannya.
1. Buat perangkat gambar dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Lakukan iterasi dari halaman 1 hingga jumlah halaman dan buat FileStream terpisah untuk setiap file keluaran bernomor.
1. Panggil metode Process() perangkat untuk halaman saat ini, lalu tutup aliran keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Merender setiap halaman PDF sebagai JPEG

Render all halaman pada 300 DPI menggunakan JpegDevice. Setiap nama file menambahkan nomor halaman berbasis satu dan .jpeg pada outputFile; berikan awalan seperti output/page- bukan nama file gambar secara lengkap.

1. Buka PDF dan ambil koleksi Halamannya.
1. Buat perangkat citra dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Lakukan iterasi dari halaman 1 hingga jumlah halaman dan buat FileStream terpisah untuk setiap file keluaran bernomor.
1. Panggil metode Process() perangkat untuk halaman saat ini, lalu tutup aliran keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Merender setiap halaman PDF sebagai PNG

Render semua halaman pada 300 DPI menggunakan PngDevice. Setiap nama file menambahkan nomor halaman (berbasis satu) dan ekstensi .png ke outputFile; berikan awalan seperti output/page- alih-alih nama file gambar lengkap.

1. Buka PDF dan ambil koleksi Halamannya.
1. Buat perangkat citra dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Lakukan iterasi dari halaman 1 hingga jumlah halaman dan buat FileStream terpisah untuk setiap file keluaran bernomor.
1. Panggil metode Process() perangkat untuk halaman saat ini, lalu tutup aliran keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Merender PNG dengan font cadangan

Render setiap halaman pada resolusi 300 DPI setelah mengatur RenderingOptions::DefaultFontName ke Arial. Pastikan Arial tersedia. Nama file keluaran ditambahkan dengan nomor halaman dan ekstensi .png setelah outputFile.

1. Buka PDF dan buat [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Buat [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/), set DefaultFontName ke Arial, dan tetapkan opsi ke perangkat.
1. Lakukan loop melalui semua halaman, proses setiap halaman menjadi stream PNG bernomor, dan tutup stream tersebut.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Mengekspor PDF ke SVG

Nonaktifkan CompressOutputToZipArchive dan atur TreatTargetFileNameAsDirectory menjadi true. Sertakan direktori tujuan sebagai outputFile; contoh ini menulis keluaran SVG, bukan arsip ZIP.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). input PDF.
1. Buat [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Set `CompressOutputToZipArchive` ke `false` dalam [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Set `TreatTargetFileNameAsDirectory` menjadi `true` di [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## Merender semua halaman ke satu TIFF

Render halaman 1 hingga jumlah halaman dokumen ke dalam satu TIFF dengan resolusi 300 DPI. Gunakan kompresi LZW, kedalaman warna default, dan SkipBlankPages=false untuk mempertahankan halaman kosong.

1. Buka PDF dan buat [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. Atur Kompresi ke LZW, Kedalaman ke Default, dan LewatiHalamanKosong ke false.
1. Buat [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) dan pengaturan.
1. Proses dokumen dari halaman 1 hingga jumlah halaman ke dalam satu aliran keluaran, lalu tutup aliran tersebut.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
