---
title: Gambar bentuk busur PDF di C++
linktitle: Tambahkan Busur
type: docs
weight: 10
url: /id/cpp/add-arc/
description: Gambar busur berwarna dan buat contoh busur terisi di dalam grafik PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat Gambar Busur Berwarna dan Terisi di PDF dengan C++
Abstract: Pelajari cara menambahkan bentuk busur ke dalam Grafik menggunakan Aspose.PDF for C++. Contoh-contoh tersebut mengonfigurasi warna garis tepi dan menggabungkan busur dengan segmen garis untuk menghasilkan gambar terisi.
---

## Menggambar busur berwarna

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400x400 dan berikan [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/). berwarna hijau.
1. Buat tiga objek [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) dengan pusat, jari-jari, dan sudut yang diberikan.
1. Atur warna garis tepi yang berbeda untuk setiap lengkungan melalui [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)..
1. Tambahkan lengkungan tersebut ke koleksi Bentuk grafik.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke koleksi paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Arc.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddArc(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto arc1 = MakeObject<Arc>(100, 100, 95, 0, 90);
    arc1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(arc1);

    auto arc2 = MakeObject<Arc>(100, 100, 90, 70, 180);
    arc2->get_GraphInfo()->set_Color(Color::get_DarkBlue());
    graph->get_Shapes()->Add(arc2);

    auto arc3 = MakeObject<Arc>(100, 100, 85, 120, 210);
    arc3->get_GraphInfo()->set_Color(Color::get_Red());
    graph->get_Shapes()->Add(arc3);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Membuat gambar busur terisi

Sumber menggabungkan busur dan segmen garis; garis tersebut merupakan bagian dari gambar terisi yang diberikan.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400-per-400 dengan border hijau.
1. Tambahkan [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) berpusat di (100, 100) dengan jari-jari 95 dan sudut 0 dan 90.
1. Setel FillColor-nya menjadi GreenYellow.
1. Tambahkan [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) melalui tiga titik yang diberikan dan atur FillColor-nya.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Arc.h>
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

void AddArcFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto arc = MakeObject<Arc>(100, 100, 95, 0, 90);
    arc->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(arc);

    auto line = MakeObject<Line>(MakeArray<float>({195, 100, 100, 100, 100, 195}));
    line->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(line);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
