---
title: Tambahkan header dan footer PDF di C++
linktitle: Tambahkan Header dan Footer
type: docs
weight: 20
url: /id/cpp/add-headers-and-footers-of-pdf-file/
description: Tambahkan teks, gambar, HTML, LaTeX, tabel, dan placeholder nomor halaman ke header dan footer PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat Header dan Footer PDF dengan Konten Campuran di C++
Abstract: Pelajari cara menambahkan konten teks, gambar, HTML, LaTeX, dan tabel ke header dan footer PDF dengan Aspose.PDF for C++. Contoh-contoh tersebut juga menunjukkan placeholder nomor halaman.
---

Tambahkan teks, gambar, HTML, LaTeX, tabel, dan placeholder nomor halaman ke header dan footer PDF menggunakan Aspose.PDF for C++.

## Menambahkan header dan footer teks

1. Buat objek [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) terpisah untuk header dan footer.
1. Tambahkan [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) ke setiap objek.
1. Atur margin dengan [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/).
1. Buka file input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tetapkan header dan footer ke setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsText(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo header"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo footer"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Menambahkan header dan footer gambar

1. Buat objek [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) terpisah menggunakan imageFile.
1. Tambahkan setiap gambar ke [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Atur margin dan tetapkan header dan footer pada setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsImage(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto headerImage = MakeObject<Image>();
    headerImage->set_File(imageFile);
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(headerImage);

    auto footerImage = MakeObject<Image>();
    footerImage->set_File(imageFile);
    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(footerImage);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        auto margin = MakeObject<MarginInfo>();
        margin->set_Left(50);
        header->set_Margin(margin);
        footer->set_Margin(margin);
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Menambahkan header dan footer HTML

README yang diberikan melaporkan bahwa contoh ini berhasil dikompilasi namun melempar kesalahan dari HtmlFragment::ConvertToPages saat penyimpanan dengan SDK 26.7.0. Penggunaan API tetap dipertahankan; verifikasilah dengan versi SDK yang Anda gunakan.

1. Buat dua objek [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Tambahkan konten [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) ke masing-masing dan atur margin.
1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tetapkan header dan footer untuk setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

// Port of AddHeaderFooterExamples.addHeaderAndFooterAsHtml.
// SDK 26.7.0 throws from HtmlFragment::ConvertToPages when saving this example.
void AddHeaderAndFooterAsHtml(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"This is an HTML <strong>Header</strong>"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"Powered by <i>Aspose.PDF</i>"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Menambahkan header dan footer LaTeX

Footer mencakup tahun literal 2025 yang diberikan dan mengisi dengan jumlah total halaman. Pertahankan atau sesuaikan konten contoh ini untuk dokumen Anda.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Baca jumlah halaman.
1. Buat objek [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) yang berisi konten [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) untuk setiap halaman.
1. Tetapkan header dan footer ke [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsLatex(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    int pageCount = document->get_Pages()->get_Count();
    for (int i = 1; i <= pageCount; i++) {
        auto header = MakeObject<HeaderFooter>();
        header->get_Paragraphs()->Add(MakeObject<TeXFragment>(u"This is a LaTeX Header. \\today\\", true));

        auto footer = MakeObject<HeaderFooter>();
        footer->get_Paragraphs()->Add(MakeObject<TeXFragment>(String::Format(u"\\copyright\\ 2025 My Company -- Page \\thepage\\ is {0}", pageCount), true));

        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Menambahkan header dan footer tabel

Lebar kolom menggunakan nilai tetap 594 dari sampel dan margin header atau footer. Sesuaikan lebar tersebut untuk ukuran halaman yang berbeda.

1. Konfigurasikan objek header dan footer [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) menggunakan Arial dari [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Buat objek [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) dan tambahkan [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) ke masing-masing.
1. Isi tabel dengan teks header dan footer serta atur margin.
1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tetapkan header dan footer ke setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsTable(System::String inputFile, System::String outputFile)
{
    auto textStateHeader = MakeObject<TextState>();
    textStateHeader->set_Font(FontRepository::FindFont(u"Arial"));
    textStateHeader->set_FontSize(12);
    textStateHeader->set_HorizontalAlignment(HorizontalAlignment::Center);

    auto textStateFooter = MakeObject<TextState>();
    textStateFooter->set_Font(FontRepository::FindFont(u"Arial"));
    textStateFooter->set_FontSize(12);
    textStateFooter->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto header = MakeObject<HeaderFooter>();
    auto footer = MakeObject<HeaderFooter>();

    auto tableHeader = MakeObject<Table>();
    tableHeader->set_ColumnWidths(String::Format(u"{0}", 594 - header->get_Margin()->get_Left() - header->get_Margin()->get_Right()));
    tableHeader->get_Rows()->Add()->get_Cells()->Add(u"This is a Table Header", textStateHeader);

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String::Format(u"{0}", 594 - footer->get_Margin()->get_Left() - footer->get_Margin()->get_Right()));
    table->get_Rows()->Add()->get_Cells()->Add(u"Powered by Aspose.PDF", textStateFooter);

    header->get_Paragraphs()->Add(tableHeader);
    footer->get_Paragraphs()->Add(table);
    footer->get_Margin()->set_Left(150);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Menggunakan placeholder nomor halaman

1. Buat objek [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Tambahkan konten [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) menggunakan $p untuk nomor halaman dan $P untuk jumlah total halaman.
1. Atur margin.
1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tetapkan header dan footer ke setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingHeaderAndFooterForPageNumbering(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p from $P"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p / $P"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```
