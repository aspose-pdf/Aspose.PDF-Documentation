---
title: Buat Hello World PDF dalam C++
linktitle: Contoh Hello World
type: docs
weight: 20
url: /id/cpp/hello-world-example/
description: Pelajari cara membuat PDF di C++ dengan Aspose.PDF, tambahkan teks "Hello, world!" dengan gaya pada koordinat yang tepat, lalu simpan dokumen.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Contoh Teks PDF C++ Langkah demi Langkah
Abstract: Buat halaman PDF dan tambahkan TextFragment bergaya pada koordinat eksplisit menggunakan Aspose.PDF for C++. Contoh ini menerapkan Times New Roman, ukuran font 12 poin, teks berwarna kuning, dan latar belakang biru sebelum menyimpan dokumen.
---

Tutorial ini menunjukkan cara membuat dokumen PDF di C++ dengan Aspose.PDF for C++. Contoh lengkap ini membuat halaman, menambahkan teks "Hello, world!" pada koordinat (100, 600), menerapkan Times New Roman dengan ukuran font 12 poin, lalu menyimpan hasilnya sebagai file PDF.

Gunakan contoh ini sebagai titik awal untuk menghasilkan PDF di aplikasi desktop, konsol, dan server. Contoh ini juga menunjukkan alur kerja dasar untuk memposisikan teks serta mengubah properti font dan latar belakang.

## Prasyarat

- Konfigurasikan file header dan pustaka SDK Aspose.PDF for C++ di proyek C++ Anda.
- Pastikan Times New Roman tersedia di lingkungan tempat aplikasi berjalan.
- Siapkan jalur yang dapat ditulis untuk file PDF hasil.

Untuk instruksi pengaturan proyek, lihat [Menginstal Aspose.PDF for C++](/pdf/id/cpp/installation/).

## Membuat PDF

Fungsi `SimpleExample` melakukan langkah-langkah berikut:

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan halaman baru dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) dengan teks "Hello, world!".
1. Tetapkan lokasi fragmen ke (100, 600) menggunakan [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Atur ukuran font menjadi 12 dan temukan Times New Roman dengan [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) di [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Atur latar belakang menjadi biru dan latar depan menjadi kuning menggunakan [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Buat [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) untuk halaman, lalu tambahkan teks dengan [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Simpan dokumen ke `outputFile` dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## Contoh kode C++

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## Menjalankan dan verifikasi

Teruskan jalur keluaran yang dapat ditulis ke `SimpleExample(outputFile)`, jalankan aplikasi, lalu buka PDF yang dihasilkan. Pastikan teks "Hello, world!" muncul di lokasi yang diminta dan bahwa warna teks serta latar belakang sesuai dengan nilai yang telah dikonfigurasi.

## Langkah selanjutnya

- [Buat PDF berisi gambar, teks, dan tabel](/pdf/id/cpp/complex-pdf-example/) dengan menggabungkan beberapa jenis konten dalam satu dokumen.
- [Buat dokumen PDF di C++](/pdf/id/cpp/working-with-documents/) untuk menjelajahi opsi pembuatan dokumen tambahan.
