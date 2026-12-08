---
title: Membuat PDF dengan gambar, teks, dan tabel di C++
linktitle: Membuat PDF yang kompleks
type: docs
weight: 30
url: /id/cpp/complex-pdf-example/
description: Membangun PDF yang berisi gambar, heading dan paragraf bermuatan gaya, serta tabel dua kolom menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menggabungkan Gambar, Teks Bergaya, dan Tabel dalam PDF C++
Abstract: Membuat PDF dengan gambar, heading yang berada di tengah, teks deskriptif, dan jadwal keberangkatan yang terformat menggunakan Aspose.PDF for C++. Contoh ini mengonfigurasi batas tabel, padding sel, warna header, serta sepuluh baris waktu keberangkatan sampel.
---

Fungsi ComplexExample menggabungkan gambar, heading, teks deskriptif, dan tabel dua kolom ke dalam PDF baru. Headings feri dan waktu keberangkatan yang disajikan merupakan konten sampel.

Konfigurasi SDK Aspose.PDF for C++ dan jadikan Arial, Times New Roman, dan Helvetica tersedia. Sediakan jalur gambar sebagai imageFile dan jalur PDF yang dapat ditulis sebagai outputFile.

## Bangun konten dokumen

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Tambahkan imageFile dengan [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) menggunakan [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830).
1. Buat heading [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) dengan Arial berukuran 24 poin, perataan tengah, dan posisi sumber (130, 720).
1. Tambahkan heading ke koleksi halaman [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/).
1. Buat deskripsi [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) menggunakan Times New Roman dengan ukuran 14 poin dan perataan kiri, lalu tambahkan ke halaman.
1. Buat [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) dengan dua kolom, masing-masing selebar 200 unit.
1. Konfigurasi batas tabel dan sel dengan [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/),, beri padding [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/),, serta atur font sel default melalui [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Tambahkan baris header melalui [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/) dengan sel 'Departs City' dan 'Departs Island', latar belakang abu-abu, serta teks berwarna WhiteSmoke.
1. Tambahkan sepuluh baris data melalui [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) dan [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/),, dimulai dari pukul 06:00 dan maju 30 menit setelah setiap sel.
1. Tambahkan tabel ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) di halaman.
1. Simpan PDF dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

Setelah menjalankan ComplexExample(imageFile, outputFile), periksa PDF yang tersimpan untuk memverifikasi penempatan gambar, format teks, dan tata letak tabel.
