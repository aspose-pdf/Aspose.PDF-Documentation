---
title: Konversi format gambar ke PDF dalam C++
linktitle: Konversi Gambar ke PDF
type: docs
weight: 60
url: /id/cpp/convert-images-format-to-pdf/
description: Konversi gambar BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM, dan SVG ke PDF dalam C++ menggunakan Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat PDF dari Gambar Raster dan Vektor dalam C++
Abstract: Pelajari cara mengonversi gambar BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM, dan SVG ke PDF menggunakan Aspose.PDF for C++. Contoh-contoh menggunakan penempatan gambar atau opsi pemuatan khusus format, serta menunjukkan penyesuaian ukuran halaman dari gambar JPEG dan penyesuaian ukuran halaman SVG.
---

Konversikan file gambar menjadi dokumen PDF menggunakan Aspose.PDF for C++. Contoh-contoh ini menempatkan gambar pada halaman PDF atau memuat format vektor dengan opsi khusus. Contoh-contoh ini juga mencakup penyesuaian ukuran halaman SVG serta dimensi halaman yang diturunkan dari bitmap JPEG.

## Mengonversi BMP ke PDF

Tempatkan gambar BMP di halaman pada dokumen PDF baru.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan atur properti File-nya ke jalur gambar masukan.
1. Tambahkan gambar ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman tersebut.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Konversikan JPEG ke PDF

Pasang gambar JPEG di sebuah halaman dalam dokumen PDF baru.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan atur properti File-nya ke jalur gambar masukan.
1. Tambahkan gambar ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Mengatur dimensi halaman PDF dari JPEG

Gunakan bitmap untuk memperoleh dimensi JPEG dan konfigurasikan ukuran halaman PDF serta marginnya.

Sumber menambahkan objek gambar yang sama dua kali; objek tersebut tetap ada di bawah ini daripada diperbaiki secara diam-diam. Tinjau outputnya jika Anda memerlukan penempatan gambar tunggal. Dimensi piksel bitmap ditetapkan langsung ke dimensi halaman PDF; contoh ini tidak menghitung ukuran halaman dari DPI gambar.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan satu halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buka file gambar dan buat System::Drawing::Bitmap.
1. Buat [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan tambahkan ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman tersebut.
1. Atur tinggi dan lebar [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) dari dimensi bitmap.
1. Atur semua margin halaman menjadi nol.
1. Tambahkan gambar ke koleksi paragraf lagi, seperti yang ditunjukkan pada sumber yang dilampirkan.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Konversikan PNG ke PDF

Taruh gambar PNG di sebuah halaman dalam dokumen PDF baru.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan atur properti File-nya ke jalur gambar masukan.
1. Tambahkan gambar ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman tersebut.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## Konversikan EMF ke PDF

Tempatkan gambar EMF di halaman dokumen PDF baru.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan atur properti File-nya ke jalur gambar masukan.
1. Tambahkan gambar ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman ini.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Mengonversi DICOM ke PDF {#convert-dicom-to-pdf}

Tempatkan gambar DICOM pada halaman dalam dokumen PDF baru.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan atur properti File-nya ke jalur DICOM.
1. Atur FileType ke ImageFileType::Dicom.
1. Tambahkan gambar ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## Konversikan TIFF ke PDF melalui aliran

Muat bitmap TIFF dan kirimkan data gambarnya ke gambar PDF melalui aliran memori.

Contoh ini membuat satu halaman PDF dan tidak melakukan iterasi atas frame TIFF. Ini bukan contoh ekspor setiap frame dari TIFF multi-halaman.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buka input TIFF sebagai aliran yang dapat dibaca dan buat System::Drawing::Bitmap.
1. Buat sebuah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan System::IO::MemoryStream.
1. Simpan bitmap ke aliran memori menggunakan enkoding TIFF.
1. Atur ImageStream gambar dan tambahkan ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## Konversikan CGM ke PDF

Muat sumber CGM dengan opsi khusus format dan simpan sebagai PDF.

1. Buat [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/).
1. Bangun [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan jalur file input dan opsi pemuatan.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Mengonversi SVG ke PDF {#convert-svg-to-pdf}

Muat sumber SVG dengan opsi khusus format dan simpan sebagai PDF.

1. Buat [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Buatlah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan jalur file masukan dan opsi pemuatan.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Mengonversi SVG dengan penyesuaian ukuran halaman

Aktifkan penyesuaian ukuran halaman otomatis dan pilih mesin konversi SVG yang digunakan oleh contoh yang diberikan.

1. Buat [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Atur AdjustPageSize menjadi true.
1. Atur ConversionEngine ke SvgLoadOptions::ConversionEngines::NewEngine.
1. Buatlah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dari jalur SVG dan opsi-opsi tersebut.
1. Simpan berkas output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
