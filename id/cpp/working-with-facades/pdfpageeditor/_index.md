---
title: Mengedit properti halaman PDF di C++
linktitle: Kelas PdfPageEditor
type: docs
weight: 120
url: /id/cpp/pdfpageeditor-class/
description: Mengubah ukuran halaman, rotasi, perataan, transisi, posisi, dan zoom serta memeriksa kotak halaman menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengubah Geometri dan Penyajian Halaman PDF di C++
Abstract: Gunakan PdfPageEditor untuk mengonfigurasi ukuran halaman, rotasi, zoom, dan pengaturan penyajian. Contoh-contoh juga membaca kotak halaman dan menghasilkan laporan properti halaman.
---

Gunakan [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) untuk mengubah ukuran halaman, rotasi, perataan, transisi, posisi, serta zoom dan periksa kotak halaman.

ProcessPages membatasi penyuntingan yang dipilih ke halaman-halaman tertentu. Contoh rotasi per-halaman memerlukan setidaknya tiga halaman. Transisi presentasi bergantung pada viewer yang menampilkan keluarannya.

Snipet-snippet tersebut merupakan fungsi contoh yang saling independen, dilengkapi dengan include SDK dan namespace contoh. Konfigurasikan Aspose.PDF for C++, sediakan sumber daya input yang dirujuk oleh contoh, serta pilih jalur output yang dapat ditulis. Contoh-contoh ini mempertahankan nama field sumber, indeks halaman, koordinat, dan opsi asli.

## Alur kerja PdfPageEditor

- [Ubah ukuran halaman PDF](#change-pdf-page-size)
- [Sunting halaman PDF](#edit-pdf-pages)
- [Dapatkan properti halaman PDF](#get-pdf-page-properties)
- [Atur rotasi halaman secara individual](#set-individual-page-rotations)
- [Putar halaman yang dipilih](#rotate-selected-pages)
- [Tetapkan properti halaman PDF](#set-pdf-page-properties)

## Mengubah ukuran halaman PDF {#change-pdf-page-size}

Pilih halaman 1 dan ubah ukurannya menjadi Letter.

1. Buat [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Ikatan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Atur halaman proses melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur ukuran halaman melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Simpan PDF yang dihasilkan dengan [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfPageEditor;

	void ChangePdfPageSize(String inputFile, String outputFile)
	{
		auto editor = MakeObject<PdfPageEditor>();
		editor->BindPdf(inputFile);

		editor->set_ProcessPages(MakeArray<int>({ 1 }));
		editor->set_PageSize(PageSize::get_PageLetter());

		editor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_PageEditor
```

## Edit halaman PDF {#edit-pdf-pages}

Konfigurasikan halaman 1 dengan ukuran Ledger, perataan kanan, rotasi 90 derajat, zoom 1, dan pengaturan waktu presentasi.

1. Buat [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Atur halaman proses melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur perataan horizontal melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur jenis transisi melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur durasi transisi melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur durasi tampilan melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur ukuran halaman melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur rotasi melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur zoom melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Baca rotasi halaman dengan [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/).
1. Baca jumlah halaman dengan [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/).
1. Simpan PDF hasil dengan [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.
1. Cetak hasil atau pesan diagnostik yang ditunjukkan dalam contoh.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <iostream>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void EditPdfPages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1}));
    editor->set_HorizontalAlignment(HorizontalAlignment::Right);
    editor->set_TransitionType(2);
    editor->set_TransitionDuration(5);
    editor->set_DisplayDuration(5);
    editor->set_PageSize(PageSize::get_PageLedger());
    editor->set_Rotation(90);
    editor->set_Zoom(1.0f);
    std::cout << editor->GetPageRotation(1) << std::endl;
    std::cout << editor->GetPages() << std::endl;

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Mendapatkan properti halaman PDF {#get-pdf-page-properties}

Tulis laporan teks yang mencakup rotasi halaman 1, jumlah total halaman, serta kotak potong, seni, bleed, potong, dan media.

1. Buat [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Tautkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Baca rotasi halaman dengan [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/).
1. Baca jumlah halaman dengan [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/).
1. Baca kotak halaman dengan [PdfPageEditor::GetPageBoxSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpageboxsize/).
1. Tuliskan nilai-nilai yang telah dikumpulkan ke dalam file teks output.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <drawing/rectangle.h>
#include <iostream>
#include <string>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void GetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);
    String report =
        String::Format(u"Page 1 Rotation: {0}\nTotal Pages: {1}\n", editor->GetPageRotation(1), editor->GetPages());
    for (const auto &box : {u"trim", u"art", u"bleed", u"crop", u"media"})
        report += String(box) + u": " + editor->GetPageBoxSize(1, box).ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Mengatur rotasi halaman individual {#set-individual-page-rotations}

Tetapkan rotasi 90, 180, dan 270 derajat pada halaman 1, 2, dan 3.

1. Buat [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Ikatkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Atur rotasi halaman melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Simpan PDF hasil dengan [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/collections/dictionary.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages1(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    auto rotations = MakeObject<System::Collections::Generic::Dictionary<int, int>>();
    rotations->Add(1, 90);
    rotations->Add(2, 180);
    rotations->Add(3, 270);
    editor->set_PageRotations(rotations);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Putar halaman yang dipilih {#rotate-selected-pages}

Putar halaman 1 dan 3 sejauh 90 derajat.

1. Buat [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Ikatan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Atur halaman proses melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Atur rotasi melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Simpan PDF hasil dengan [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages2(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1, 3}));
    editor->set_Rotation(90);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Tetapkan properti halaman PDF {#set-pdf-page-properties}

Pindahkan konten halaman sejauh (100, 100) dan atur zoom ke 2.

1. Buat [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Tautkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Pindahkan konten halaman dengan [PdfPageEditor::MovePosition()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/moveposition/).
1. Setel zoom melalui [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) menggunakan nilai contoh.
1. Simpan PDF hasil dengan [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void SetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->MovePosition(100, 100);
    editor->set_Zoom(2.0f);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```
