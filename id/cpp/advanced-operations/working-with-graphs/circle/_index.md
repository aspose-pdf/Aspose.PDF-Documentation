---
title: Gambar bentuk lingkaran PDF di C++
linktitle: Tambahkan Lingkaran
type: docs
weight: 20
url: /id/cpp/add-circle/
description: Tambahkan lingkaran berkerangka atau lingkaran berisi teks ke dalam grafik PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gambar dan Labeli Lingkaran Berisi PDF di C++
Abstract: Pelajari cara membuat bentuk lingkaran dalam Grafik PDF dengan Aspose.PDF for C++. Contoh-contoh tersebut mengatur warna kerangka dan isi, serta melampirkan label teks ke lingkaran berisi.
---

## Menggambar sebuah lingkaran berkerangka

1. Buat sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan sebuah halaman.
1. Buat sebuah [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400 kali 200 dengan border berwarna hijau.
1. Buat sebuah [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) yang berada di tengah pada koordinat (100, 100) dengan jari-jari 40.
1. Atur warna stroke-nya menjadi GreenYellow dan tambahkan ke Shapes.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCircle(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## Menggambar lingkaran berisi dengan teks

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400x200 dengan border hijau.
1. Buat [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) dan konfigurasikan stroke serta isinya melalui [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Tetapkan [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) yang berisi Lingkaran ke bentuk tersebut.
1. Tambahkan lingkaran ke dalam Shapes.
1. Tambahkan [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) ke paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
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

void AddCircleFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    circle->get_GraphInfo()->set_FillColor(Color::get_Green());
    circle->set_Text(MakeObject<TextFragment>(u"Circle"));
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
