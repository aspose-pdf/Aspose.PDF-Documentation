---
title: Memutar Teks PDF dalam C++
linktitle: Memutar Teks
type: docs
weight: 50
url: /id/cpp/rotate-text-inside-pdf/
description: Memutar fragmen teks PDF individual dan paragraf seluruhnya menggunakan TextBuilder dan paragraf halaman dalam C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengontrol rotasi fragmen teks PDF dan paragraf dalam C++
Abstract: Membuat teks PDF terputar menggunakan TextFragmentState dan TextParagraph. Bandingkan fragmen yang ditempatkan, baris paragraf yang diputar secara individual, aliran paragraf halaman, dan rotasi paragraf multiline lengkap.
---

Menerapkan rotasi pada sebuah fragmen melalui TextState-nya atau memutar TextParagraph secara lengkap. Contoh-contoh ini menghasilkan dokumen baru dengan teks terputar; bukan memutar teks yang ada dalam PDF masukan.

## Sebelum Anda memulai

Konfigurasikan proyek C++ dengan Aspose.PDF for C++ dan terapkan lisensi Anda jika tersedia. Cuplikan kode berfungsi secara mandiri yang diadaptasi dari contoh yang disediakan: kualifikasi header dan namespace proyek contoh telah dihapus, sedangkan operasi PDF tetap dipertahankan. Sertakan header yang ditampilkan bersama setiap fungsi dan panggil fungsi tersebut dari aplikasi Anda. Fungsi pembantu, bila diperlukan, disertakan dalam blok yang sama.

Teruskan jalur PDF tujuan sebagai `outputFile`. Sebagian besar fungsi membuat teks sendiri dan tidak menggunakan `inputFile`; pengecualian yang membaca teks, gambar, atau font dijelaskan di bawah ini. Pastikan font yang disebutkan dalam setiap contoh tersedia.

API utama yang digunakan di sini adalah [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).

## Putar fragmen teks

### Putar fragmen yang diposisikan dengan TextBuilder

Buat tiga fragmen pada posisi horizontal yang berbeda. Biarkan fragmen pertama tidak diputar, dan putar dua fragmen berikutnya sebesar 45 dan 90 derajat, lalu tambahkan masing-masing fragmen dengan TextBuilder.

1. Buat sebuah halaman dan atur posisi serta font dari tiga fragmen teks.
1. Biarkan fragmen pertama tidak diputar dan atur rotasi fragmen-fragmen lainnya menjadi 45 dan 90 derajat.
1. Tambahkan masing-masing fragmen dengan [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Simpan PDF ke `outputFile` menggunakan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### Putar baris-baris paragraf secara individu

Tambahkan tiga fragmen ke dalam paragraf di (200, 600). Putar fragmen pertama sebesar 45 derajat dan fragmen ketiga sebesar -45 derajat, sementara fragmen tengah dibiarkan tanpa rotasi.

1. Buat sebuah halaman dan tempatkan [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) di (200, 600).
1. Putar fragmen pertama dan ketiga masing-masing sebesar 45 dan -45 derajat, serta biarkan fragmen tengah tidak diputar.
1. Tambahkan ketiga fragmen sebagai baris-baris dan tambahkan paragraf dengan [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### Putar fragmen dalam aliran paragraf pada halaman

Tambahkan tiga fragmen langsung ke paragraf halaman. Biarkan yang pertama tidak diputar dan atur rotasi 315 dan 270 derajat pada dua fragmen lainnya.

1. Buat [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) dan gayakan tiga fragmen teks.
1. Biarkan fragmen pertama tidak diputar dan atur rotasi fragmen lainnya menjadi 315 dan 270 derajat.
1. Tambahkan fragmen langsung ke paragraf halaman.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## Putar seluruh paragraf

### Putar paragraf multiline

Gunakan helper rotatedLine yang disertakan untuk membuat tiga baris bergaya per paragraf. Gambar empat paragraf pada koordinat (200, 600) dengan rotasi sebesar 45, 135, 225, dan 315 derajat.

1. Buat sebuah halaman dan gunakan `rotatedLine()` untuk membangun fragmen teks bergaya.
1. Buat empat paragraf pada koordinat (200, 600) dengan rotasi sebesar 45, 135, 225, dan 315 derajat.
1. Tambahkan tiga baris ke setiap paragraf dan tambahkan paragraf-paragraf tersebut dengan [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Simpan PDF ke `outputFile` menggunakan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## Topik teks terkait

- [Bekerja dengan teks](/pdf/id/cpp/working-with-text/)
- [Menambahkan Teks ke PDF di C++](/pdf/id/cpp/add-text-to-pdf-file/)
- [Menambahkan Tooltip ke Teks PDF di C++](/pdf/id/cpp/pdf-tooltip/)
- [Menggunakan FloatingBox untuk Tata Letak PDF di C++](/pdf/id/cpp/floating-box/)
- [Mengganti Teks dalam PDF dengan C++](/pdf/id/cpp/replace-text-in-pdf/)
- [Mencari dan Mengekstrak Teks PDF dalam C++](/pdf/id/cpp/search-and-get-text-from-pdf/)
- [Memformat Teks PDF dalam C++](/pdf/id/cpp/text-formatting-inside-pdf/)

Untuk tipe dan anggota tambahan, lihat [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
