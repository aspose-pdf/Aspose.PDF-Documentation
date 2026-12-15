---
title: Dapatkan, perbarui, dan perluas bookmark PDF dalam C++
linktitle: Dapatkan, Perbarui, dan Perluas sebuah Bookmark
type: docs
weight: 20
url: /id/cpp/get-update-and-expand-bookmark/
description: Baca judul bookmark, gaya, dan nomor halaman, perbarui bookmark anak, serta perluas kerangka tingkat atas menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Periksa Target Kerangka PDF dan Perbarui Tampilan Bookmark dalam C++
Abstract: Baca properti bookmark dan nomor halaman tujuannya menggunakan Aspose.PDF for C++. Contoh-contoh tersebut juga memperbarui bookmark anak pertama serta mengonfigurasi dokumen untuk menampilkan kerangka tingkat atas yang terbuka lebar.
---

Gunakan contoh-contoh ini untuk memeriksa properti kerangka atau mengubah bookmark yang sudah ada. Contoh pembaruan memerlukan entri tingkat atas pertama yang memiliki setidaknya satu anak.

Konfigurasikan Aspose.PDF for C++ dan buat direktori output sebelum menjalankan contoh-contoh yang menyimpan file. Cuplikan kode tetap mempertahankan include sumber, parameter fungsi, koordinat, dan pengaturan tindakan, dengan header runner proyek dihilangkan.

## Membaca penunjuk tingkat atas

Cetak judul, tanda miring, tanda tebal, dan warna setiap penunjuk tingkat atas.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lakukan iterasi pada indeks [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) berbasis satu.
1. Baca dan cetak properti judul dan gaya [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## Membaca penanda halaman anak

Cetak properti penanda halaman tingkat atas dan properti yang sama untuk anak langsung mereka. Contoh ini tidak rekursif ke level yang lebih dalam.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/). dokumen.
1. Baca setiap [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) dan cetak judul serta gayanya.
1. Enumerasi anak langsung item tersebut dan cetak propertinya.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## Membaca nomor halaman bookmark

Gunakan PdfBookmarkEditor untuk mengekstrak bookmark dan mencetak judul, halaman target, dan tindakan. Indentasi dibangun dari Setiap tingkatan bookmark.

1. Buat [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) dan ikatkan input PDF.
1. Panggil [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/).
1. Baca setiap tingkatan [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/), judul, nomor halaman, dan tindakan lalu cetak.
1. Tutup [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## Memperbarui bookmark anak

Pilih anak pertama dari bookmark tingkat atas pertama, ubah namanya menjadi Updated Outline, dan aktifkan teks tebal dan miring. Input harus berisi hierarki tersebut.

1. Buka PDF input dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) pertama dari pohon kerangka dokumen.
1. Pilih anak pertamanya menggunakan [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/).
1. Atur judul anak, flag miring, dan flag tebal.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## Perluas bookmark tingkat atas

Tetapkan mode halaman dokumen ke UseOutlines dan tandai setiap bookmark tingkat atas sebagai terbuka. Contoh ini tidak secara rekursif menetapkan properti Open pada setiap anak turunannya.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tetapkan [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) ke UseOutlines.
1. Iterasi melalui [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/). tingkat atas.
1. Set [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) to true for each item.
1. Save the result with [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
