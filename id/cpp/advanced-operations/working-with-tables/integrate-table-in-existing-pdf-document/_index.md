---
title: Buat Tabel PDF dari CSV di C++
linktitle: Integrasi Tabel dengan Sumber Data
type: docs
weight: 30
url: /id/cpp/integrate-table/
description: Baca kolom CSV terpilih dan tulis tabel ke PDF dalam C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Impor Data CSV ke dalam Tabel PDF di C++
Abstract: Baca catatan yang dipisahkan koma dan peta header-nya ke kolom tabel terpilih. Tulis header dan hingga 20 baris data ke PDF baru.
---

## Membuat tabel PDF dari data CSV

Impor CSV memetakan empat bidang (kota, negara, populasi, dan ISO3) ke dalam tabel PDF dengan header berlatar belakang abu-abu dan hingga 20 baris data.

1. Baca baris-baris CSV ke dalam baris-baris dan temukan empat nama header yang diperlukan.
2. Buat [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) dengan batas luar dan batas bawah untuk setiap sel.
3. Salin header dan hingga 20 baris data dalam urutan kolom yang dipilih. Gunakan string kosong untuk nilai yang hilang dan beri warna latar belakang pada sel-sel header.
4. Tambahkan tabel ke halaman dalam [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) baru dan simpan PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## Topik terkait meja

- [Bekerja dengan Tabel](/pdf/id/cpp/working-with-tables/)
- [Menambahkan Tabel](/pdf/id/cpp/add-table-in-existing-pdf-document/)
- [Mengekstrak Tabel](/pdf/id/cpp/extract-table-from-existing-pdf-document/)
- [Memanipulasi Tabel](/pdf/id/cpp/manipulate-tables-in-existing-pdf/)
- [Menghapus Tabel](/pdf/id/cpp/remove-tables-from-existing-pdf/)
