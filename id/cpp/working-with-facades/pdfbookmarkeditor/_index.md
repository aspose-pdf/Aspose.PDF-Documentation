---
title: Kelola bookmark PDF dalam C++
linktitle: Kelas PdfBookmarkEditor
type: docs
weight: 50
url: /id/cpp/pdfbookmarkeditor-class/
description: Buat hierarki bookmark dan bookmark halaman, periksa serta perbarui judul, hapus bookmark, serta pertukarkan XML bookmark menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat dan Pertukarkan Bookmark PDF dalam C++
Abstract: Gunakan PdfBookmarkEditor untuk menambahkan bookmark halaman dan hierarki induk-anak. Contoh tambahan mencakup pemeriksaan bookmark, pembaruan judul, penghapusan entri, serta impor atau ekspor XML.
---

Gunakan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) untuk membuat hirarki bookmark dan bookmark halaman, memeriksa serta memperbarui judul, menghapus bookmark, dan menukar XML bookmark.

Gunakan PDF input dengan nomor halaman dan judul penanda yang dirujuk oleh setiap contoh. Contoh daftar halaman menunjukkan satu pasangan title/page meskipun nama fungsinya mengacu pada rentang.

Potongan kode adalah fungsi contoh yang mandiri, dilengkapi dengan include SDK dan namespace contoh. Konfigurasikan Aspose.PDF for C++, sediakan sumber daya input yang dirujuk oleh contoh, dan pilih jalur keluaran yang dapat ditulis. Contoh-contoh tersebut mempertahankan nama field sumber, indeks halaman, koordinat, dan opsi asli.

## Alur kerja PdfBookmarkEditor

- [Tambahkan bookmark di dalam file PDF yang sudah ada](#add-bookmark-in-an-existing-pdf-file)
- [Tambahkan bookmark anak di dalam file PDF yang sudah ada](#add-child-bookmark-in-an-existing-pdf-file)
- [Buat bookmark pada halaman tertentu](#create-bookmark-of-a-particular-page)
- [Buat penanda halaman untuk rentang halaman](#create-bookmarks-of-a-range-of-pages)
- [Buat bookmark untuk semua halaman dengan properti](#create-bookmarks-of-all-pages-with-properties)
- [Buat bookmark untuk semua halaman](#create-bookmarks-of-all-pages)
- [Hapus semua bookmark](#delete-all-bookmarks)
- [Hapus bookmark tertentu](#delete-particular-bookmark)
- [Ekspor bookmark ke XML](#export-bookmarks-to-xml)
- [Dapatkan penanda dari dokumen](#get-bookmarks-from-document)
- [Impor bookmark dari XML](#import-bookmarks-from-xml)
- [Perbarui bookmark yang sudah ada](#update-existing-bookmark)

## Menambahkan bookmark di file PDF yang sudah ada {#add-bookmark-in-an-existing-pdf-file}

Buat Bookmark Baru yang menargetkan halaman 1.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Ikatan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat penanda [PdfBookmarkEditor::CreateBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/createbookmarks/).
1. Simpan PDF yang dihasilkan dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddBookmarkInAnExistingPdfFile(String inputFile, String outputFile)
{
    auto bookmark = MakeObject<Bookmark>();
    bookmark->set_PageNumber(1);
    bookmark->set_Title(u"New Bookmark");

    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    bookmarkEditor->CreateBookmarks(bookmark);

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Menambahkan bookmark anak dalam file PDF yang sudah ada {#add-child-bookmark-in-an-existing-pdf-file}

Buat tanda buku Induk dengan Anak Pertama dan Anak Kedua yang mengarah ke halaman 1 dan 2.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Menghubungkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat bookmark dengan [PdfBookmarkEditor::CreateBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/createbookmarks/).
1. Simpan PDF hasil dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddChildBookmarkInAnExistingPdfFile(String inputFile, String outputFile)
{
    auto bookmarks = MakeObject<Bookmarks>();
    auto childBookmark1 = MakeObject<Bookmark>();
    childBookmark1->set_PageNumber(1);
    childBookmark1->set_Title(u"First Child");
    auto childBookmark2 = MakeObject<Bookmark>();
    childBookmark2->set_PageNumber(2);
    childBookmark2->set_Title(u"Second Child");
    bookmarks->Add(childBookmark1);
    bookmarks->Add(childBookmark2);
    auto bookmark = MakeObject<Bookmark>();
    bookmark->set_Action(u"GoTo");
    bookmark->set_PageNumber(1);
    bookmark->set_Title(u"Parent");
    bookmark->set_ChildItems(bookmarks);

    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    bookmarkEditor->CreateBookmarks(bookmark);

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Membuat bookmark pada halaman tertentu {#create-bookmark-of-a-particular-page}

Buat Nama Penanda Tautan yang menargetkan halaman 2.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Hubungkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat penanda halaman dengan [PdfBookmarkEditor::CreateBookmarkOfPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/createbookmarkofpage/).
1. Simpan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`. hasil dalam PDF.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateBookmarkOfAParticularPage(String inputFile, String outputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    bookmarkEditor->CreateBookmarkOfPage(u"Bookmark Name", 2);

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Membuat bookmark untuk rentang halaman tertentu {#create-bookmarks-of-a-range-of-pages}

Terkirimkan sebuah array yang berisi judul 'First' dan sebuah array yang berisi halaman 1 ke CreateBookmarkOfPage().

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat bookmark halaman dengan [PdfBookmarkEditor::CreateBookmarkOfPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/createbookmarkofpage/).
1. Simpan PDF yang dihasilkan dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateBookmarksOfARangeOfPages(String inputFile, String outputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    auto bookmarkList = MakeArray<String>({u"First"});

    auto pageList = MakeArray<int32_t>({1});

    bookmarkEditor->CreateBookmarkOfPage(bookmarkList, pageList);

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Membuat bookmark untuk semua halaman dengan properti {#create-bookmarks-of-all-pages-with-properties}

Buat penanda halaman dengan teks hijau dan kedua flag gaya diaktifkan.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Menghubungkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat penanda dengan [PdfBookmarkEditor::CreateBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/createbookmarks/).
1. Simpan PDF hasil dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using DrawingColor = System::Drawing::Color;

void CreateBookmarksOfAllPagesWithProperties(String inputFile, String outputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    bookmarkEditor->CreateBookmarks(DrawingColor::get_Green(), true, true);

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Membuat bookmark untuk semua halaman {#create-bookmarks-of-all-pages}

Buat bookmark untuk semua halaman dokumen.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat penanda dengan [PdfBookmarkEditor::CreateBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/createbookmarks/).
1. Simpan PDF hasil dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateBookmarksOfAllPages(String inputFile, String outputFile)
	{
		auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

		bookmarkEditor->BindPdf(inputFile);

		bookmarkEditor->CreateBookmarks();

		bookmarkEditor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Menghapus semua bookmark {#delete-all-bookmarks}

Hapus setiap bookmark di dalam dokumen.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Menghubungkan input [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). dengan PDF.
1. Hapus bookmark dengan [PdfBookmarkEditor::DeleteBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/deletebookmarks/).
1. Simpan PDF yang dihasilkan dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void DeleteAllBookmarks(String inputFile, String outputFile)
	{
		auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

		bookmarkEditor->BindPdf(inputFile);

		bookmarkEditor->DeleteBookmarks();

		bookmarkEditor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Menghapus bookmark tertentu {#delete-particular-bookmark}

Hapus bookmark yang cocok dengan judul Page2.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Menghubungkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Hapus bookmark dengan [PdfBookmarkEditor::DeleteBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/deletebookmarks/).
1. Simpan PDF yang dihasilkan dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteParticularBookmark(String inputFile, String outputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    bookmarkEditor->DeleteBookmarks(u"Page2");

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Mengekspor bookmark ke XML {#export-bookmarks-to-xml}

Ekspor markah ke file keluaran XML.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ekspor [PdfBookmarkEditor::ExportBookmarksToXML()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/exportbookmarkstoxml/). XML.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExportBookmarksToXML(String inputFile, String outputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    bookmarkEditor->ExportBookmarksToXML(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Mendapatkan bookmark dari dokumen {#get-bookmarks-from-document}

Ekstrak bookmark dan tuliskan setiap judul, nomor halaman, dan tindakan ke dalam laporan teks.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Baca bookmark dengan [PdfBookmarkEditor::ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/).
1. Tulis nilai-nilai yang telah dikumpulkan ke dalam file teks keluaran.

```cpp
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <string>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void GetBookmarksFromDocument(String inputFile, String outputFile)
	{
		auto editor = MakeObject<PdfBookmarkEditor>();
		editor->BindPdf(inputFile);
		String report;
		for (auto bookmark : editor->ExtractBookmarks())
		{
			report += u"Title: " + bookmark->get_Title() + u"\nPage Number: " +
				String::FromUtf8(std::to_string(bookmark->get_PageNumber())) + u"\nBookmark Action: " +
				bookmark->get_Action() + u"\n";
		}
		System::IO::File::WriteAllText(outputFile, report);
	}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Mengimpor penanda dari XML {#import-bookmarks-from-xml}

Impor data bookmark dari file XML yang disediakan dan simpan PDF.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Impor bookmark XML dengan [PdfBookmarkEditor::ImportBookmarksWithXML()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/importbookmarkswithxml/).
1. Simpan PDF yang dihasilkan dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ImportBookmarksFromXML(String inputFile, String outputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);

    auto xmlFile = inputFile.Replace(u".pdf", u".xml");

    bookmarkEditor->ImportBookmarksWithXML(xmlFile);

    bookmarkEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_BookmarkEditor
```

## Perbarui bookmark yang sudah ada {#update-existing-bookmark}

Perbarui judul bookmark yang sudah ada menggunakan ModifyBookmarks().

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).
1. Menghubungkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ubah judul bookmark dengan [PdfBookmarkEditor::ModifyBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/modifybookmarks/).
1. Simpan PDF yang dihasilkan dengan [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_BookmarkEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void UpdateExistingBookmark(String inputFile, String outputFile)
	{
		auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

		bookmarkEditor->BindPdf(inputFile);

		bookmarkEditor->ModifyBookmarks(u"New Bookmark", u"New Title");

		bookmarkEditor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_BookmarkEditor
```
