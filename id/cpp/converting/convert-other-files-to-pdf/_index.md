---
title: Konversikan format file lain ke PDF dalam C++
linktitle: Konversikan format file lain ke PDF
type: docs
weight: 80
url: /id/cpp/convert-other-files-to-pdf/
description: Konversikan teks, LaTeX, Markdown, PostScript, XPS, dan XML dengan stylesheet XSL-FO ke PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat PDF dari Teks, LaTeX, Markdown, dan XPS dalam C++
Abstract: Pelajari cara membuat PDF dari teks biasa atau teks terformat, LaTeX, Markdown, PostScript, XPS, dan XML dengan Aspose.PDF for C++. Contoh-contoh tersebut mencakup pemisahan halaman, folder font PostScript kustom, serta konversi XML dengan stylesheet XSL-FO.
---

Buat dokumen PDF dari teks, markup, dan format deskripsi halaman menggunakan Aspose.PDF for C++.
Gunakan opsi pemuatan khusus format untuk LaTeX, Markdown, PostScript, XPS, dan XML dengan stylesheet XSL-FO, atau bangun paragraf PDF dari file teks.

## Mengonversi teks biasa menjadi PDF

Baca seluruh file teks dan letakkan isinya dalam fragmen teks PDF.

1. Baca file masukan dengan System::IO::File::ReadAllText().
1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) yang berisi teks tersebut.
1. Tambahkan fragmen ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## Mengonversi teks terformat sebelumnya dengan pemisah halaman

Proses file teks baris demi baris menggunakan font monospaced dan marker form-feed eksplisit.

Pastikan Courier New tersedia. Baris yang diawali dengan form feed dianggap sebagai penanda pemisah halaman; teks lain pada baris tersebut tidak ditambahkan. Pada penanda tersebut, pemrosesan dihentikan jika jumlah halaman sudah lebih dari 3.

1. Baca file masukan dengan System::IO::File::ReadAllLines().
1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong dan tambahkan halaman dengan [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Atur margin kiri dan kanan serta konfigurasikan font Courier New 12-point melalui [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/).
1. Iterasi melalui baris-baris dan periksa keberadaan karakter form-feed di awal.
1. Tambahkan halaman dan terapkan kembali format saat penanda pemutusan halaman (form-feed) ditemukan, dengan memperhatikan penjaga jumlah halaman sumber.
1. Untuk baris lain, tambahkan [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) ke halaman.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## Mengonversi LaTeX ke PDF

Muat sumber LaTeX dengan opsi khusus format dan simpan sebagai PDF.

1. Buat [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/).
1. Buat sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan jalur file input dan opsi pemuatan.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Mengonversi Markdown ke PDF

Muat sumber Markdown dengan opsi khusus format dan simpan sebagai PDF.

1. Buat [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/).
1. Bangun sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan jalur file masukan dan opsi pemuatan.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## Konversikan PostScript ke PDF

Muat sumber PostScript dengan opsi khusus format dan simpan sebagai PDF.

1. Buat [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan jalur file masukan dan opsi pemuatan.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Mengonversi PostScript dengan folder font khusus

Sediakan folder pencarian font saat memuat file PostScript.

Gantikan jalur folder Windows contoh dengan direktori yang tersedia di sistem Anda. Nama berkas sumber dan fungsi tetap mempertahankan ejaan yang salah "avdanced" dari contoh yang diberikan.

1. Buat [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Buat sebuah array yang berisi jalur folder font.
1. Tetapkan array ke FontsFolders.
1. Buatlah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dari jalur masukan dan opsi yang diberikan.
1. Simpan berkas keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Konversikan XPS menjadi PDF

Muat sumber XPS dengan opsi khusus format dan simpan sebagai PDF.

1. Buat [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/).
1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan jalur file masukan dan opsi pemuatan.
1. Simpan file keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Mengonversi XML dengan stylesheet XSL-FO {#convert-xml-with-an-xsl-fo-stylesheet}

Muat XML dengan lembar gaya XSLT pendamping melalui XslFoLoadOptions.

Sediakan XML dan file XSLT yang sesuai. Substitusi path mengharapkan format .xml dalam huruf kecil; kesalahan parsing dikonfigurasi untuk langsung memunculkan pengecualian.

1. Turunkan jalur stylesheet dengan mengganti .xml dalam jalur masukan dengan .xslt.
1. Buat [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) dengan path stylesheet.
1. Atur ParsingErrorsHandlingType menjadi ThrowExceptionImmediately.
1. Bangun sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dari jalur dan opsi XML.
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
