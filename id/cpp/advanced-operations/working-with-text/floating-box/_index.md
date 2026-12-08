---
title: Gunakan FloatingBox untuk Tata Letak PDF di C++
linktitle: Menggunakan FloatingBox
type: docs
weight: 30
url: /id/cpp/floating-box/
description: Buat wadah FloatingBox dengan border, kolom, warna latar belakang, offset, dan perataan dalam dokumen PDF menggunakan C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Bangun wadah teks mengambang dan tata letak kolom di C++
Abstract: Tempatkan teks di dalam wadah FloatingBox dengan Aspose.PDF for C++. Konfigurasikan border, lebar dan jarak kolom, warna latar belakang, penempatan absolut, serta perataan horizontal dan vertikal.
---

FloatingBox mengelompokkan paragraf di dalam wadah yang dapat dikonfigurasi. Gunakan untuk blok teks berbingkai, tata letak kolom, latar belakang, dan konten halaman yang diposisikan. Setiap contoh di bawah ini membuat dokumen PDF baru.

## Sebelum Anda memulai

Konfigurasikan proyek C++ dengan Aspose.PDF for C++ dan terapkan lisensi Anda jika tersedia. cuplikan kode berupa fungsi-fungsi mandiri yang diadaptasi dari contoh yang disediakan: kualifikasi header dan namespace proyek contoh telah dihapus, sedangkan operasi PDF dipertahankan. Sertakan header yang ditunjukkan untuk setiap fungsi dan panggil fungsi tersebut dari aplikasi Anda. Fungsi pembantu, bila diperlukan, disertakan dalam blok yang sama.

Tetapkan jalur PDF tujuan sebagai `outputFile`. Sebagian besar fungsi membuat teks sendiri dan tidak menggunakan `inputFile`; pengecualian yang membaca teks, gambar, atau font dijelaskan di bawah ini. Pastikan font yang disebutkan dalam setiap contoh tersedia.

API utama yang digunakan di sini adalah [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Penggunaan FloatingBox Dasar

### Membuat wadah teks berbingkai

Buat FloatingBox berukuran 400 kali 30 poin dengan border hijau gelap, nonaktifkan pengulangan, dan tambahkan fragmen teks sebelum menambahkan kotak tersebut ke paragraf halaman.

1. Buat sebuah halaman dan sebuah [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) berukuran 400 kali 30 poin dengan border hijau gelap.
1. Matikan pengulangan kotak, tambahkan fragmen teks ke dalam kotak, dan tambahkan kotak tersebut ke paragraf halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Dukungan multi-kolom

### Alirkan teks ke tiga kolom

Hitung lebar kolom dari lebar halaman, margin, dan celah 10 poin. Konfigurasikan tiga kolom pada FloatingBox yang berulang dan tambahkan sepuluh salinan paragraf yang diberikan.

1. Buat sebuah halaman dan hitung lebar kolom dari lebar halaman, margin, dan celah 10 poin.
1. Konfigurasikan [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) berulang dengan tiga kolom serta lebar dan jarak yang dihitung.
1. Tambahkan sepuluh salinan paragraf ke dalam kotak dan tambahkan kotak tersebut ke halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Mulai setiap paragraf di sebuah kolom

Gunakan pengaturan tiga kolom yang sama dan atur IsFirstParagraphInColumn pada setiap fragmen yang ditambahkan untuk memaksa awal kolom.

1. Buat sebuah halaman dan atur pengulangan [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) dengan tiga kolom yang dipisahkan oleh celah sebesar 10 poin.
1. Aktifkan [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) pada setiap fragmen sebelum menambahkannya ke kotak.
1. Tambahkan kotak ke paragraf halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Latar belakang dan posisi

### Mengatur warna latar belakang

Buat kotak berukuran 400 kali 30 poin dengan latar belakang hijau muda dan pengulangan dinonaktifkan.

1. Buat halaman dan [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) berukuran 400 kali 30 poin dengan latar belakang hijau muda.
1. Matikan pengulangan, tambahkan teks ke dalam kotak, dan tambahkan kotak tersebut ke paragraf halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Posisikan kotak dengan offset

Atur Top menjadi 45 dan Left menjadi 15, pilih posisi Absolut, dan tambahkan kotak berbingkai di antara dua fragmen teks biasa.

1. Buatlah sebuah [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) yang diberi border dan tambahkan fragmen teks ke dalamnya.
1. Set `Top` to 45, `Left` to 15, and the positioning mode to `Absolute`.
1. Masukkan kotak di antara dua fragmen teks dalam paragraf halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### Sejajarkan wadah mengambang

Buat tiga kotak berbatas berukuran 100 x 100 poin yang rapih di sebelah kanan. Bandingkan penyesuaian vertikal bawah, tengah, dan atas.

1. Buatlah [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) dan tiga kotak berbatas berukuran 100 kali 100 poin dengan teks.
1. Rata kanan kotak-kotak tersebut dan atur perataan vertikalnya masing-masing ke bawah, tengah, dan atas.
1. Tambahkan ketiga kotak ke dalam paragraf halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## Topik teks terkait

- [Bekerja dengan teks](/pdf/id/cpp/working-with-text/)
- [Menambah Teks ke PDF dalam C++](/pdf/id/cpp/add-text-to-pdf-file/)
- [Tambahkan Tooltip ke Teks PDF dalam C++](/pdf/id/cpp/pdf-tooltip/)
- [Ganti Teks dalam PDF dengan C++](/pdf/id/cpp/replace-text-in-pdf/)
- [Putar Teks PDF dalam C++](/pdf/id/cpp/rotate-text-inside-pdf/)
- [Cari dan Ekstrak Teks PDF dalam C++](/pdf/id/cpp/search-and-get-text-from-pdf/)
- [Format PDF Teks dalam C++](/pdf/id/cpp/text-formatting-inside-pdf/)

Untuk tipe dan anggota tambahan, lihat [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
