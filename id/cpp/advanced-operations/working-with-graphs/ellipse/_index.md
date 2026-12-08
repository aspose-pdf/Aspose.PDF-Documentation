---
title: Gambarkan elips PDF dalam C++
linktitle: Tambahkan Elips
type: docs
weight: 60
url: /id/cpp/add-ellipse/
description: Buat elips ber轮廓 dan terisi dengan label teks menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gambar, Isi, dan Beri Label Bentuk Elips dalam PDF dengan C++
Abstract: Pelajari cara menambahkan bentuk elips dan mengonfigurasi warnanya dalam Aspose.PDF for C++. Halaman ini mencakup contoh outline dengan label teks, elips terisi yang tumpang tindih, dan contoh pemformatan teks yang dinonaktifkan secara terpisah.
---

## Menggambar elips dan beri label pada satu bentuk

1. Buat sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat sebuah [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400-x-400 dengan border berwarna hijau.
1. Buat dua objek [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) menggunakan posisi dan dimensi yang telah disediakan.
1. Atur warna stroke masing-masing.
1. Berikan sebuah [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) yang berisi Ellipse pada bentuk pertama.
1. Tambahkan kedua bentuk tersebut ke dalam grafik.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;
using namespace Aspose::Pdf::Text;

void AddEllipse(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(150, 100, 120, 60);
    ellipse1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    ellipse1->set_Text(MakeObject<TextFragment>(u"Ellipse"));
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(50, 50, 18, 300);
    ellipse2->get_GraphInfo()->set_Color(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Menggambar elips berisi

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan sebuah halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400 kali 400 dengan border berwarna hijau.
1. Buat dua objek [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/).
1. Atur nilai FillColor mereka menjadi GreenYellow dan DarkRed.
1. Tambahkan elips ke Shapes.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateEllipseFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(100, 100, 120, 180);
    ellipse1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(200, 150, 180, 120);
    ellipse2->get_GraphInfo()->set_FillColor(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
