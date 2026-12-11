---
title: Hapus Tabel dari Dokumen PDF yang Sudah Ada di C++
linktitle: Menghapus Tabel
type: docs
weight: 50
url: /id/cpp/remove-tables-from-existing-pdf/
description: Hapus tabel pertama yang terdeteksi atau semua tabel yang terdeteksi dari halaman PDF yang dipilih di C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Tabel PDF yang Terdeteksi dengan TableAbsorber di C++
Abstract: Temukan tabel pada halaman PDF yang dipilih dan hapus satu atau semua tabel yang terdeteksi. Kedua contoh tersebut memproses halaman pertama.
---

## Menghapus tabel pertama dari sebuah halaman

Setelah mendeteksi tabel di halaman 1, kode menghapus tabel pertama dan menyimpan PDF yang telah dimodifikasi.

1. Buka PDF masukan sebagai [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan pilih halaman 1.
2. Panggil [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) untuk menemukan tabel-tabel di halaman tersebut.
3. Panggil [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) dengan tabel pertama yang terdeteksi dan simpan PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## Menghapus semua tabel yang terdeteksi dari sebuah halaman

Untuk membersihkan halaman 1 dari tabel yang terdeteksi, kode menghapus masing-masing tabel dan menyimpan PDF yang telah diperbarui.

1. Buka PDF masukan sebagai [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan pilih halaman 1.
2. Panggil [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) untuk menemukan tabel-tabel di halaman tersebut.
3. Salin objek [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) yang terdeteksi ke dalam vektor sebelum menghapusnya.
4. Panggil [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) untuk setiap tabel yang disalin dan simpan PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## Topik terkait tabel

- [Bekerja dengan Tabel](/pdf/id/cpp/working-with-tables/)
- [Menambahkan Tabel](/pdf/id/cpp/add-table-in-existing-pdf-document/)
- [Mengekstrak Tabel](/pdf/id/cpp/extract-table-from-existing-pdf-document/)
- [Mengintegrasikan Tabel dengan Sumber Data](/pdf/id/cpp/integrate-table/)
- [Memanipulasi Tabel](/pdf/id/cpp/manipulate-tables-in-existing-pdf/)
