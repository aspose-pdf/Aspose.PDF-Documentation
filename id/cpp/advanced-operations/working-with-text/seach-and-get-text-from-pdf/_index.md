---
title: Cari dan Ekstrak Teks PDF di C++
linktitle: Cari dan Dapatkan Teks
type: docs
weight: 60
url: /id/cpp/search-and-get-text-from-pdf/
description: Cari dan ekstrak teks PDF, periksa properti fragmen, gunakan ekspresi reguler, serta tambahkan tautan ke kecocokan menggunakan C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekstrak teks PDF dan periksa hasil pencarian di C++
Abstract: Gunakan TextAbsorber untuk string yang diekstrak dan TextFragmentAbsorber untuk fragmen teks beserta propertinya. Contoh mencakup filter halaman dan wilayah, ekspresi reguler, pola ganda, pemeriksaan gaya, hiperlink, serta output gambar halaman.
---

Gunakan TextAbsorber saat Anda memerlukan string teks dan TextFragmentAbsorber saat Anda memerlukan kecocokan individu, posisi, atau properti font. Contoh-contoh ini membaca teks PDF yang sudah ada; mereka tidak melakukan OCR pada gambar hasil pemindaian. Indeks halaman pada contoh C++ ini dimulai dari 1.

## Sebelum Anda memulai

Konfigurasikan proyek C++ dengan Aspose.PDF for C++ dan terapkan lisensi Anda jika tersedia. Cuplikan kode tersebut berupa fungsi-fungsi yang berdiri sendiri yang diadaptasi dari contoh-contoh yang diberikan: kualifikasi header dan namespace proyek-contoh telah dihapus, sedangkan operasi PDF dipertahankan. Sertakan header yang ditunjukkan pada setiap fungsi dan panggil fungsi tersebut dari aplikasi Anda. Fungsi pembantu, bila diperlukan, disertakan dalam blok yang sama.

Tuliskan jalur PDF yang sudah ada sebagai `inputFile`. Contoh yang mengakses halaman ke-2 memerlukan setidaknya dua halaman. Contoh yang hanya berjalan di konsol tidak menggunakan `outputFile`; contoh hyperlink menulis PDF, dan contoh merender halaman menulis file PNG.

API utama yang digunakan di sini adalah [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/), [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Mengekstrak teks dan periksa fragmen

### Mengekstrak teks dari wilayah di semua halaman

Gunakan ekstraksi teks murni dan kotak pencarian (0, 0, 842, 250), lalu kunjungi setiap halaman. Cetak string hasil ekstraksi tersebut; meskipun terdapat label konsol, ini bukan merupakan jumlah fragmen.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan buat [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) dalam mode ekstraksi [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Batasi ekstraksi pada persegi panjang (0, 0, 842, 250) dan kunjungi setiap halaman.
1. Cetak teks yang telah diekstraksi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Mengekstrak teks dari wilayah pada halaman 2

Gunakan pengaturan ekstraksi dan persegi panjang yang sama, tetapi kunjungi hanya halaman 2. Dokumen masukan harus memiliki setidaknya dua halaman.

1. Buka sebuah PDF yang berisi setidaknya dua halaman sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan buat sebuah [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) dalam mode [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Batasi ekstraksi ke persegi panjang (0, 0, 842, 250) dan kunjungi halaman 2.
1. Cetak teks yang telah diekstraksi.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Periksa properti fragmen teks

Kunjungi semua halaman dan cetak setiap fragmen teks, posisi, indentasi X dan Y, nama font, aksesibilitas font, dan flag embedding, status subset, ukuran, serta warna latar depan.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan kunjungi semua halaman dengan [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Baca teks, posisi, nama font, dan flag setiap fragmen, ukuran font, serta warna latar depan.
1. Cetak properti yang telah dikumpulkan.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### Temukan frasa di halaman 2

Cari halaman 2 untuk kata 'whale' dan cetak teks serta posisi dari setiap hasil.

1. Buka sebuah PDF yang berisi setidaknya dua halaman sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan buat sebuah [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) untuk `whale`.
1. Kunjungi halaman 2 dan cetak teks serta posisi setiap kecocokan.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Gunakan kembali penyerap pada kunjungan berikutnya

Cari halaman 1 untuk kata 'whale' dan cetak hasil akumulasi. Kemudian kunjungi halaman 2 dan seluruh dokumen dengan absorber yang sama sebelum mencetak lagi. Kunjungan berulang dapat mengakumulasi kecocokan berulang; ini bukan laporan per halaman yang sudah dihapus duplikasinya.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan atur frasa penyerap ke `whale`.
1. Kunjungi halaman 1 dan cetak kecocokannya.
1. Gunakan kembali absorber yang sama untuk membuka halaman 2 dan kemudian seluruh dokumen.
1. Cetak kecocokan yang terakumulasi, termasuk duplikat apa pun.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## Frasa dan pola pencarian

### Cari frasa di wilayah halaman

Cari gajah dalam rentang (0, 0, 842, 250) pada halaman 2 dan cetak setiap kecocokan beserta posisinya.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan konfigurasikan [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) untuk `elephant` di dalam (0, 0, 842, 250).
1. Kunjungi halaman 2 dan cetak setiap kecocokan beserta posisinya.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Cari dengan ekspresi reguler

Cari halaman 2 untuk angka desimal menggunakan pola \d+\.\d+ dengan pencarian ekspresi reguler diaktifkan.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan konfigurasi [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) dengan pola bilangan desimal `\d+\.\d+` serta pencarian ekspresi reguler.
1. Kunjungi halaman 2 dan cetak setiap kecocokan beserta posisinya.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Cari beberapa pola

Cari setiap halaman menggunakan ekspresi reguler paus dan gajah yang terpisah. Baca setiap kumpulan hasil pola dari RegexResults dan tampilkan teks fragmen beserta posisinya.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan buat penyerap dengan ekspresi reguler terpisah untuk `whale` dan `elephant`.
1. Kunjungi semua halaman dan ambil setiap pola cocokan dari [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Cetak teks dan posisi setiap kecocokan.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## Menggunakan dan periksa hasil pencarian

### Ubah kata yang cocok menjadi tautan hiper

Di halaman 1, cari kata 'whale' atau 'elephant', beri gaya setiap kecocokan berupa teks berwarna biru dan bergaris bawah, serta tetapkan WebHyperlink Wikipedia berdasarkan kata yang cocok. Simpan PDF yang telah dimodifikasi.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan cari halaman 1 untuk `whale` atau `elephant` menggunakan ekspresi reguler.
1. Berikan gaya pada setiap fragmen yang cocok dengan warna biru dan garis bawah.
1. Tetapkan [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) ke artikel Wikipedia untuk kata yang cocok.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### Periksa fragment tebal dan tak terlihat

Kunjungi halaman 1 dan cetak fragmen-fragmen yang nilainya FontStyle sama dengan Bold, serta fragmen-fragmen dengan Invisible diaktifkan. Pemeriksaan kesetaraan ini membidik nilai Bold secara tepat, bukan pada setiap kombinasi yang mengandung flag bold.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan kumpulkan fragmen teks dari halaman 1.
1. Cetak teks fragmen yang gaya font-nya sama dengan `Bold`.
1. Periksa flag [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) secara independen dan cetak teks fragmen yang ditandai sebagai tidak terlihat.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### Merender halaman dan laporkan koordinat teks

Cari rentang non-spasi di setiap halaman, render setiap halaman ke PNG pada resolusi 150 DPI, dan cetak koordinat Y atas fragmen dan halaman. Berikan outputFile yang diakhiri dengan .png sehingga nomor halaman dapat dimasukkan ke dalam setiap nama output. Implementasi yang diberikan tidak menggambar anotasi penyorotan atau menyimpan PDF yang disorot.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan konfigurasi penyerap ekspresi reguler untuk mencocokkan rentangan tanpa spasi.
1. Kunjungi setiap halaman dan render ke PNG bernomor pada 150 DPI dengan [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/).
1. Cetak koordinat Y atas dari setiap fragmen yang cocok bersama dengan koordinat Y atas dari halaman.

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## Topik teks terkait

- [Bekerja dengan teks](/pdf/id/cpp/working-with-text/)
- [Menambahkan Teks ke PDF dalam C++](/pdf/id/cpp/add-text-to-pdf-file/)
- [Tambahkan Tooltip ke Teks PDF dalam C++](/pdf/id/cpp/pdf-tooltip/)
- [Gunakan FloatingBox untuk Tata Letak PDF dalam C++](/pdf/id/cpp/floating-box/)
- [Ganti Teks dalam PDF dengan C++](/pdf/id/cpp/replace-text-in-pdf/)
- [Memutar Teks PDF dalam C++](/pdf/id/cpp/rotate-text-inside-pdf/)
- [Format PDF Teks dalam C++](/pdf/id/cpp/text-formatting-inside-pdf/)

Untuk tipe dan anggota tambahan, lihat [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
