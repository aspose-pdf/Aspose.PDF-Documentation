---
title: Menambah dan menghapus PDF bookmark di C++
linktitle: Menambah dan Menghapus Bookmark
type: docs
weight: 10
url: /id/cpp/add-and-delete-bookmark/
description: Membuat bookmark dan hierarki kerangka induk-anak serta menghapus satu atau semua bookmark menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membangun dan Menghapus Hierarki Bookmark PDF di C++
Abstract: Gunakan OutlineItemCollection dan OutlineCollection untuk menambah dan menghapus bookmark PDF. Contoh-contoh ini membuat tujuan halaman, membangun hierarki induk-anak, serta menghapus bookmark berdasarkan judul atau menghapus seluruh pohon kerangka.
---

Bookmark PDF adalah entri dalam pohon kerangka dokumen. Contoh-contoh ini menambahkan bookmark yang menargetkan halaman 1, menyusun hierarki induk-anak, serta menghapus entri kerangka.

Konfigurasikan Aspose.PDF for C++ dan buat direktori output sebelum menjalankan contoh-contoh yang menyimpan file. Cuplikan kode tetap mempertahankan include sumber, parameter fungsi, koordinat, dan pengaturan tindakan, dengan header runner proyek dihilangkan.

## Menambahkan pranala bookmark

Buat bookmarkOutline Tebal Miring Test yang mengarah ke halaman 1.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) di pohon outline dokumen.
1. Atur judul, flag miring, dan flag tebalnya.
1. Tetapkan [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) yang menargetkan halaman 1.
1. Tambahkan item dengan [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Test Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);
    pdfOutline->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(1)));

    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## Menambahkan tanda buku anak

Buat kerangka induk dengan Kerangka Anak bersarang, keduanya dicetak tebal dan miring. Contoh ini membangun hierarki tanpa memberikan tujuan atau tindakan pada kedua item.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat objek [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) induk dan anak.
1. Atur judul dan gaya teks keduanya.
1. Tambahkan anak ke induk dengan [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/).
1. Tambahkan induk ke dokumen [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddChildBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Parent Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);

    auto pdfChildOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfChildOutline->set_Title(u"Child Outline");
    pdfChildOutline->set_Italic(true);
    pdfChildOutline->set_Bold(true);

    pdfOutline->Add(pdfChildOutline);
    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## Menghapus bookmark berdasarkan judul

Hapus entri kerangka yang bernama Child Outline menggunakan kelebihan berbasis judul.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/). dokumen.
1. Panggil [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) dengan Child Outline.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete(u"Child Outline");
    document->Save(outputFile);
}
```

## Menghapus semua bookmark

Hapus entri kerangka dokumen dengan overload Delete() tanpa argumen.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) pada kumpulan kerangka dokumen.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete();
    document->Save(outputFile);
}
```
