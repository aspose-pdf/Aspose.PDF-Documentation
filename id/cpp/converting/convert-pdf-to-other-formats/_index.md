---
title: Mengonversi PDF ke format file lain dalam C++
linktitle: Mengonversi PDF ke Format Lain
type: docs
weight: 90
url: /id/cpp/convert-pdf-to-other-formats/
description: Mengekspor PDF ke EPUB, TeX, teks, XPS, XML, Markdown, dan MobiXML.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengekspor PDF ke Format Lain Menggunakan C++
Abstract: Mengekspor PDF dengan opsi penyimpanan khusus format atau nilai SaveFormat. Contoh teks memproses hanya halaman 1, sedangkan contoh XML mengharapkan input PDF yang ditandai.
---

Mengekspor PDF ke EPUB, TeX, teks, XPS, XML, Markdown, dan MobiXML.

Konfigurasikan Aspose.PDF for C++ sebelum menjalankan fungsi-fungsi ini. Sertakan berkas input yang sudah ada dan jalur tujuan yang dapat ditulis; buat terlebih dahulu direktori output yang diperlukan. Setiap fungsi merupakan contoh independen, dan opsi-opsinya tidak diteruskan ke contoh lain.

## Konversikan PDF ke EPUB

Gunakan SaveFormat::Epub dengan pengaturan ekspor EPUB bawaan SDK.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) yang ditampilkan di bawah ini.
1. Ekspor dokumen dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## Mengubah PDF menjadi TeX

Simpan PDF dengan TeXSaveOptions.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Mengekspor teks dari halaman pertama

Gunakan TextDevice untuk memproses hanya halaman 1 ke dalam stream keluaran. Input harus berisi setidaknya satu halaman; contoh ini tidak mengekstrak teks dari halaman-halaman berikutnya.

1. Buka PDF input dan buat [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/).
1. Buka FileStream keluaran dalam mode pembuatan.
1. Tetapkan Pages[1] dan stream ke [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process(), lalu tutup stream-nya.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## Konversikan PDF ke XPS

Setel XpsSaveOptions::UseEmbeddedTrueTypeFonts menjadi true sebelum menyimpan.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Set `UseEmbeddedTrueTypeFonts` ke `true` di [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## Mengonversi PDF bertanda menjadi XML

Gunakan SaveFormat::Xml dengan input PDF yang ditandai. Ini adalah contoh ekspor dokumen, bukan alur kerja OCR atau pemetaan skema XML sembarang.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) yang ditunjukkan di bawah ini.
1. Ekspor dokumen dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## Mengonversi PDF ke Markdown

Set ResourcesDirectoryName ke images dan UseImageHtmlTag ke true dalam MarkdownSaveOptions.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Setel `ResourcesDirectoryName` menjadi `u"images"` di [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Setel `UseImageHtmlTag` menjadi `true` dalam [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), dengan melewatkan jalur keluaran dan opsi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## Konversikan PDF ke MobiXML

Gunakan SaveFormat::MobiXml untuk mengekspor konten MobiXML.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) yang ditampilkan di bawah ini.
1. Ekspor dokumen dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## Panduan konversi terkait

- [PDF Konversi](/pdf/id/cpp/converting/)
