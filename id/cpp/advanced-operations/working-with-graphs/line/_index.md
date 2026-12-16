---
title: Gambar garis PDF dalam C++
linktitle: Tambah Garis
type: docs
weight: 40
url: /id/cpp/add-line/
description: Gambar garis putus-putus dan diagonal yang membentang sepanjang halaman, serta periksa contoh garis dinonaktifkan menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: gayakan Garis PDF dan Gambar Diagonal Sejauh Halaman dalam C++
Abstract: Pelajari cara mengonfigurasi pola putus-putus garis dan menggambar diagonal sejauh halaman PDF dengan Aspose.PDF for C++. Contoh garis dasar yang disediakan juga disertakan dengan pernyataan penggambarannya dibiarkan dikomentari.
---

## Garis dasar: contoh sumber yang dinonaktifkan

Pembuatan halaman dan semua pernyataan menggambar di-comment. Kode aktif hanya membuat dokumen dan memanggil Save(); tidak menggambar garis atau menambahkan halaman secara eksplisit.

1. Buatlah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Periksa bagian halaman yang di-comment, pernyataan pembuatan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), dan [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/).
1. Tinjau pengaturan tanda hubung yang di-comment dan penambahan ke Shapes.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddLine(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto line = MakeObject<Line>(MakeArray<float>({100, 100, 200, 100}));
    line->get_GraphInfo()->set_DashArray(MakeArray<int>({0, 1, 0}));
    line->get_GraphInfo()->set_DashPhase(1);
    graph->get_Shapes()->Add(line);

    document->Save(outputFile);
}
```

## Menggambar sebuah garis dengan pola tanda hubung

Koordinat baris sumber melebihi lebar grafik yang dideklarasikan. Tinjau ulang dimensi grafik dan perilaku batas saat mengadaptasi contoh ini.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 100 kali 400 dan tambahkan ke paragraf halaman.
1. Buat [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) dari (100, 100) hingga (200, 100).
1. Atur warna goresan menjadi merah.
1. Atur DashArray menjadi {0, 1, 0} dan DashPhase menjadi 1 melalui [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Tambahkan baris ke Shapes.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddDottedDashedLine(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto line = MakeObject<Line>(MakeArray<float>({100, 100, 200, 100}));
    line->get_GraphInfo()->set_Color(Color::get_Red());
    line->get_GraphInfo()->set_DashArray(MakeArray<int>({0, 1, 0}));
    line->get_GraphInfo()->set_DashPhase(1);
    graph->get_Shapes()->Add(line);

    document->Save(outputFile);
}
```

## Menggambar dua diagonal di seluruh halaman

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Atur semua margin halaman menjadi nol.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) dengan lebar dan tinggi halaman.
1. Baca koordinat sudut persegi panjang halaman.
1. Buat dua objek [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) yang menghubungkan sudut yang berlawanan.
1. Tambahkan kedua garis tersebut ke Shapes.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void DrawLineAcrossPage(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->get_Margin()->set_Left(0);
    page->get_PageInfo()->get_Margin()->set_Right(0);
    page->get_PageInfo()->get_Margin()->set_Bottom(0);
    page->get_PageInfo()->get_Margin()->set_Top(0);

    auto graph = MakeObject<Graph>(page->get_PageInfo()->get_Width(), page->get_PageInfo()->get_Height());
    const float x1 = static_cast<float>(page->get_Rect()->get_LLX());
    const float x2 = static_cast<float>(page->get_Rect()->get_URX());
    const float y1 = static_cast<float>(page->get_Rect()->get_URY());
    const float y2 = static_cast<float>(page->get_Rect()->get_LLY());
    auto line = MakeObject<Line>(MakeArray<float>({x1, y1, x2, y2}));
    graph->get_Shapes()->Add(line);

    auto line2 = MakeObject<Line>(MakeArray<float>({x1, y2, x2, y1}));
    graph->get_Shapes()->Add(line2);
    page->get_Paragraphs()->Add(graph);

    document->Save(outputFile);
}
```
