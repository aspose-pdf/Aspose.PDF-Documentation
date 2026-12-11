---
title: Konversikan PDF ke PowerPoint dalam C++
linktitle: Konversikan PDF ke PowerPoint
type: docs
weight: 50
url: /id/cpp/convert-pdf-to-powerpoint/
description: Ekspor PDF ke PPTX dengan pengaturan bawaan, slide berbasis gambar, atau resolusi gambar yang telah dikonfigurasi.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF ke PowerPoint Menggunakan C++
Abstract: Gunakan PptxSaveOptions untuk mengekspor konten PDF ke PowerPoint. Bandingkan output default dengan slide berbasis gambar dan pengaturan resolusi gambar yang terpisah.
---

Ekspor PDF ke PPTX dengan pengaturan bawaan, slide berbasis gambar, atau resolusi gambar yang telah dikonfigurasi.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan file input yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori output yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh independen, dan opsi yang diberlakukan pada satu contoh tidak digunakan pada contoh lainnya.

## Mengonversi PDF ke PPTX

Simpan dokumen menggunakan PptxSaveOptions.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, dengan menyertakan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Mengekspor slide sebagai gambar

Setel SlidesAsImages ke true untuk mengekspor konten slide sebagai gambar.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Atur `SlidesAsImages` menjadi `true` di [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan menyertakan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxSlidesAsImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_SlidesAsImages(true);
		document->Save(outputFile, options);
	}
}
```

## Mengatur resolusi gambar PPTX

Set ImageResolution ke 300. Variant ini tidak mengaktifkan SlidesAsImages.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Atur `ImageResolution` menjadi `300` di [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewati jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_ImageResolution(300);
		document->Save(outputFile, options);
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
