---
title: Konversi OFD, EPS, dan PCL ke PDF dalam C++
linktitle: Konversi OFD, EPS, dan PCL ke PDF
type: docs
weight: 85
url: /id/cpp/convert-additional-files-to-pdf/
description: Muat file OFD, EPS, dan PCL dengan opsi khusus format dan simpan sebagai PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor OFD, EPS, dan PCL ke PDF Menggunakan C++
Abstract: Gunakan opsi pemuatan khusus untuk input OFD dan PCL atau opsi pemuatan PostScript untuk EPS. Contoh PCL memungkinkan penekanan kesalahan sebelum menyimpan PDF.
---

Muat file OFD, EPS, dan PCL dengan opsi khusus format dan simpan sebagai PDF.

Konfigurasikan Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan file input yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori keluaran yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh independen, dan opsi-opsinya tidak diteruskan ke contoh lainnya.

Untuk teks, LaTeX, Markdown, PostScript, XPS, dan XML dengan XSL-FO, lihat [Konversi Format File Lain Menjadi PDF](/pdf/id/cpp/convert-other-files-to-pdf/).

## Mengonversi OFD menjadi PDF

Gunakan OfdLoadOptions untuk memuat dokumen OFD.

1. Buat [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/).
1. Muat `inputFile` ke dalam [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan opsi pemuatan.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Mengonversi EPS ke PDF

Gunakan PsLoadOptions untuk memuat dokumen Encapsulated PostScript.

1. Buat [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Muat `inputFile` ke dalam [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan opsi pemuatan.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Mengonversi PCL ke PDF

Atur PclLoadOptions::SupressErrors menjadi true sebelum memuat file PCL. Contoh yang diberikan menekan kesalahan konversi PCL.

1. Buat [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Atur `SupressErrors` menjadi `true` dalam [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Muat `inputFile` ke dalam [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan opsi pemuatan.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
