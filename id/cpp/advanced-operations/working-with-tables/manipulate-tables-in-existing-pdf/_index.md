---
title: Perbarui Tabel dalam Dokumen PDF yang Sudah Ada di C++
linktitle: Memanipulasi Tabel
type: docs
weight: 40
url: /id/cpp/manipulate-tables-in-existing-pdf/
description: Ubah teks sel atau ganti tabel yang terdeteksi di halaman pertama PDF di C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Sunting Teks Tabel PDF dan Ganti Tabel di C++
Abstract: Gunakan TableAbsorber untuk mengidentifikasi tabel pada halaman PDF. Perbarui fragmen sel atau ganti tabel yang terdeteksi dengan tabel yang baru dibuat.
---

## Mengganti teks dalam sel tabel

Untuk memperbarui satu sel, kode mengubah fragmen teks kedua pada sel kiri atas dari tabel pertama yang terdeteksi di halaman 1 dan menyimpan PDF.

1. Buka PDF masukan sebagai [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan pilih halaman 1.
2. Panggil [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) untuk menemukan tabel-tabel pada halaman tersebut.
3. Pilih tabel pertama, baris pertamanya, dan [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/). pertamanya.
4. Tetapkan teks [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) kedua ke `New Value`. Contoh ini memerlukan setidaknya dua fragmen teks di dalam sel tersebut.
5. Simpan [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) ke PDF keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## Mengganti tabel yang sudah ada

Tabel baru dengan dua baris dan tiga kolom menggantikan tabel pertama yang terdeteksi di halaman 1.

1. Buka PDF masukan sebagai [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan pilih halaman 1.
2. Panggil [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) untuk menemukan tabel-tabel di halaman tersebut.
3. Buat [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) baru dengan dua baris, tiga kolom, dan batas sel default.
4. Panggil [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) untuk menggantikan tabel pertama yang terdeteksi, lalu simpan PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## Topik Tabel Terkait

- [Bekerja dengan Tabel](/pdf/id/cpp/working-with-tables/)
- [Menambahkan Tabel](/pdf/id/cpp/add-table-in-existing-pdf-document/)
- [Mengekstraksi Tabel](/pdf/id/cpp/extract-table-from-existing-pdf-document/)
- [Mengintegrasikan Tabel dengan Sumber Data](/pdf/id/cpp/integrate-table/)
- [Menghapus Tabel](/pdf/id/cpp/remove-tables-from-existing-pdf/)
