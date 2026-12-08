---
title: Konversi PDF ke DOC dan DOCX dalam C++
linktitle: Konversi PDF ke Word
type: docs
weight: 10
url: /id/cpp/convert-pdf-to-word/
description: Ekspor PDF ke DOC atau DOCX dan atur pengenalan teks, akhir baris, pengenalan poin, serta resolusi gambar.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor PDF ke Word Menggunakan C++
Abstract: Buat file DOC dan DOCX dengan DocSaveOptions. Contoh-contoh terpisah mengatur pengenalan alur yang ditingkatkan, pengembalian akhir baris, pengenalan poin, serta resolusi gambar 300-DPI.
---

Ekspor PDF ke DOC atau DOCX dan atur pengenalan teks, akhir baris, pengenalan poin, serta resolusi gambar.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan file input yang sudah ada dan jalur tujuan yang dapat ditulis; buat direktori output yang diperlukan terlebih dahulu. Setiap fungsi merupakan contoh yang independen, dan opsi-opsinya tidak ditransfer ke contoh lainnya.

## Konversikan PDF ke DOC

Pilih DocSaveOptions::DocFormat::Doc untuk keluaran Word DOC.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). input PDF.
1. Buat [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `Format` ke `DocSaveOptions::DocFormat::Doc` di [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDoc(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::Doc);
		document->Save(outputFile, options);
	}
}
```

## Konversikan PDF ke DOCX

Pilih DocSaveOptions::DocFormat::DocX untuk output DOCX.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `Format` ke `DocSaveOptions::DocFormat::DocX` dalam [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		document->Save(outputFile, options);
	}
}
```

## Menggunakan pengenalan aliran yang ditingkatkan

Atur RecognitionMode::EnhancedFlow untuk mengonfigurasi cara pengonversi merekonstruksi teks yang mengalir.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF input.
1. Buat [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `Format` ke `DocSaveOptions::DocFormat::DocX` dalam [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Atur `Mode` menjadi `DocSaveOptions::RecognitionMode::EnhancedFlow` di [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/),, sertakan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxEnhancedFlow(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_Mode(DocSaveOptions::RecognitionMode::EnhancedFlow);
		document->Save(outputFile, options);
	}
}
```

## Menambahkan baris baru di akhir baris

Atur AddReturnToLineEnd menjadi true saat mengekspor DOCX.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `Format` menjadi `DocSaveOptions::DocFormat::DocX` di [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `AddReturnToLineEnd` ke `true` dalam [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan menyertakan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithLineBreaks(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_AddReturnToLineEnd(true);
		document->Save(outputFile, options);
	}
}
```

## Mengenali poin-poin

Aktifkan RecognizeBullets untuk keluaran DOCX.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). input PDF.
1. Buat [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `Format` menjadi `DocSaveOptions::DocFormat::DocX` di [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Set `RecognizeBullets` ke `true` dalam [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithBullets(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_RecognizeBullets(true);
		document->Save(outputFile, options);
	}
}
```

## Tetapkan resolusi gambar DOCX

Set ImageResolutionX dan ImageResolutionY ke 300 untuk gambar yang diekspor.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Atur `Format` menjadi `DocSaveOptions::DocFormat::DocX` dalam [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Atur `ImageResolutionX` menjadi `300` dalam [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Atur `ImageResolutionY` menjadi `300` di [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewati jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_ImageResolutionX(300);
		options->set_ImageResolutionY(300);
		document->Save(outputFile, options);
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
