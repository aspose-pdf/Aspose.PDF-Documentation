---
title: Ekstrak Tabel dari PDF di C++
linktitle: Mengekstrak Tabel
type: docs
weight: 20
url: /id/cpp/extract-table-from-existing-pdf-document/
description: Baca baris tabel, sel, dan segmen teks dari PDF yang sudah ada di C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Baca Konten Tabel PDF dengan TableAbsorber di C++
Abstract: Pindai setiap halaman PDF untuk menemukan tabel menggunakan TableAbsorber. Baca segmen teks dari setiap sel yang terdeteksi dan cetak barisnya ke konsol.
---

## Mengekstrak tabel dari setiap halaman

Memindai setiap halaman dari PDF yang sudah ada menghasilkan teks dari tabel yang terdeteksi, yang kemudian dicetak oleh kode ke konsol satu baris per baris.

1. Buka PDF input sebagai [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan lakukan iterasi terhadap halaman-halamannya.
2. Buat [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) baru untuk setiap halaman dan panggil [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)..
3. Telusuri baris [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) dan objek [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/). Cetak segmen teks setiap sel dan akhiri setiap baris dengan baris baru.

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
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## Topik terkait tabel

- [Bekerja dengan Tabel](/pdf/id/cpp/working-with-tables/)
- [Menambahkan Tabel](/pdf/id/cpp/add-table-in-existing-pdf-document/)
- [Mengintegrasikan Tabel dengan Sumber Data](/pdf/id/cpp/integrate-table/)
- [Memanipulasi Tabel](/pdf/id/cpp/manipulate-tables-in-existing-pdf/)
- [Menghapus Tabel](/pdf/id/cpp/remove-tables-from-existing-pdf/)
