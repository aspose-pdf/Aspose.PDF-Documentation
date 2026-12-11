---
title: Menambahkan nomor halaman pada PDF dalam C++
linktitle: Stempel Nomor Halaman
type: docs
weight: 120
url: /id/cpp/add-page-number/
description: Menambahkan stempel nomor halaman pada halaman pertama PDF atau menggunakan stempel angka Romawi pada semua halaman dengan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memberi Nomor PDF dengan Stempel Desimal atau Romawi dalam C++
Abstract: Pelajari cara menambahkan stempel nomor halaman pada halaman pertama PDF menggunakan Aspose.PDF for C++. Contoh kedua menerapkan stempel angka Romawi pada semua halaman.
---

Menambahkan stempel nomor halaman pada halaman pertama PDF atau menggunakan stempel angka Romawi pada semua halaman dengan Aspose.PDF for C++.

## Berikan nomor pada halaman pertama

Hanya halaman pertama yang di-stempel. Jumlah total halaman dimasukkan ke dalam string format.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/) dan atur Format menggunakan # sebagai placeholder untuk halaman saat ini.
1. Atur margin bawah, perataan, dan StartingNumber ke 1.
1. Konfigurasikan state teks dengan Arial dari [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Panggil [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) di halaman 1.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_Format(String::Format(u"Page # of {0}", document->get_Pages()->get_Count()));
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(1);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    document->get_Pages()->idx_get(1)->AddStamp(pageNumberStamp);
    document->Save(outputFile);
}
```

## Nomori semua halaman menggunakan angka Romawi

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/) dengan StartingNumber diatur ke 42.
1. Atur [NumberingStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/numberingstyle/) ke NumeralsRomanUppercase.
1. Konfigurasikan perataan, margin, dan keadaan teks.
1. Panggil [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) untuk setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStampRoman(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(42);
    pageNumberStamp->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    for (const auto& page : document->get_Pages()) {
        page->AddStamp(pageNumberStamp);
    }
    document->Save(outputFile);
}
```
