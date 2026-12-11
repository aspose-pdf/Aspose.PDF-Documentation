---
title: Gambar persegi panjang PDF dalam C++
linktitle: Tambahkan Persegi Panjang
type: docs
weight: 50
url: /id/cpp/add-rectangle/
description: Buat contoh persegi panjang berisi, warna alpha, isi gradien, dan penumpukan grafik menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Isi Persegi Panjang PDF dan Kontrol Transparansi serta Penumpukan dalam C++
Abstract: Pelajari cara menggaya gambar persegi panjang dengan warna solid, saluran alpha, dan gradien aksial dalam Aspose.PDF for C++. Contoh-contoh juga mengatur nilai ZIndex Grafik serta menyimpan contoh persegi panjang outline yang dinonaktifkan.
---

## Persegi panjang outline: contoh sumber yang dinonaktifkan

Pernyataan gambar dan pembuatan halaman di-comment. Sebagaimana disediakan, fungsi ini tidak menggambar persegi panjang atau menambahkan halaman secara eksplisit.

1. Buat sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Periksa pernyataan halaman, teks, [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/),, dan [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) yang di-comment.
1. Tinjau pemanggilan batas grafik dan penambahan bentuk yang di-comment.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;
using namespace Aspose::Pdf::Text;

void AddRectangle(String outputFile)
{
    auto document = MakeObject<Document>();
    //auto page = document->get_Pages()->Add();
    //auto textFragment = MakeObject<TextFragment>(u"Rectangle");
    //page->get_Paragraphs()->Add(textFragment);

    //auto graph = MakeObject<Graph>(400.0, 300.0);
    //page->get_Paragraphs()->Add(graph);
    //graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    //auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(20, 20, 350, 250);
    //graph->get_Shapes()->Add(rectangle);
    //page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

## Menggambar sebuah persegi panjang berisi warna

1. Buat sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat sebuah [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400 kali 400 dan tambahkan ke halaman.
1. Buat sebuah drawing [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) di posisi (100, 100) dengan lebar 200 dan tinggi 120.
1. Atur FillColor-nya menjadi merah melalui [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Tambahkan persegi panjang ke Shapes.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateRectangleFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 200, 120);
    rectangle->get_GraphInfo()->set_FillColor(Color::get_Red());
    graph->get_Shapes()->Add(rectangle);

    document->Save(outputFile);
}
```

## Menggunakan warna isian saluran alpha

Persegi panjang yang diberikan memanjang di luar lebar grafik yang dideklarasikan. Ingat geometri ini saat mengevaluasi gambar atau mengaktifkan pemeriksaan batas.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan sebuah halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 100 kali 400 dan tambahkan ke halaman tersebut.
1. Buat dua objek gambar [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) yang saling tumpang tindih.
1. Gunakan [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/)::FromArgb() dengan nilai alpha 128 dan 160 untuk isian mereka.
1. Tambahkan kedua persegi panjang ke Shapes.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateRectangleWithAlphaColorChannel(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 200, 120);
    rectangle->get_GraphInfo()->set_FillColor(Color::FromArgb(128, 244, 180, 0));
    graph->get_Shapes()->Add(rectangle);

    auto rectangle1 = MakeObject<Aspose::Pdf::Drawing::Rectangle>(200, 150, 200, 100);
    rectangle1->get_GraphInfo()->set_FillColor(Color::FromArgb(160, 120, 0, 120));
    graph->get_Shapes()->Add(rectangle1);

    document->Save(outputFile);
}
```

## Menggunakan pengisi gradien aksial

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Buat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) berukuran 400 kali 400 dan tambahkan ke halaman.
1. Buat [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/). gambar berukuran 300 kali 300.
1. Buat [GradientAxialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientaxialshading/) dari merah ke biru dan atur titik awal serta titik akhirnya.
1. Tetapkan ke sebuah PatternColorSpace [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/) dan gunakan warna tersebut sebagai FillColor.
1. Tambahkan persegi panjang ke Shapes.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientAxialShading.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddDrawingWithGradientFill(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(0, 0, 300, 300);
    auto gradientColor = MakeObject<Color>();
    auto gradientSettings = MakeObject<GradientAxialShading>(Color::get_Red(), Color::get_Blue());
    gradientSettings->set_Start(MakeObject<Point>(0, 0));
    gradientSettings->set_End(MakeObject<Point>(350, 350));
    gradientColor->set_PatternColorSpace(gradientSettings);
    rectangle->get_GraphInfo()->set_FillColor(gradientColor);
    graph->get_Shapes()->Add(rectangle);

    document->Save(outputFile);
}
```

## Kendalikan urutan tumpukan grafik

ZIndex diatur pada grafik yang berisi setiap persegi panjang, bukan pada persegi panjang itu sendiri.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan satu halaman.
1. Atur ukuran halaman menjadi 375 x 300 dan atur margin kiri serta atas menjadi nol.
1. Gunakan addRectangleToPage() untuk membuat [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) terpisah untuk setiap [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/).
1. Atur IsChangePosition menjadi false dan posisikan setiap grafik menggunakan Left dan Top.
1. Tetapkan nilai ZIndex 2, 1, dan 0 secara berurutan untuk grafik merah, biru, dan hijau.
1. Tambahkan setiap grafik ke dalam paragraf halaman.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

static void addRectangleToPage(SharedPtr<Page> page, float x, float y, float width, float height,
                               SharedPtr<Color> color, int zIndex)
{
    auto graph = MakeObject<Graph>(static_cast<double>(width), static_cast<double>(height));
    graph->set_IsChangePosition(false);
    graph->set_Left(x);
    graph->set_Top(y);
    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(0, 0, width, height);
    rectangle->get_GraphInfo()->set_FillColor(color);
    rectangle->get_GraphInfo()->set_Color(color);
    graph->get_Shapes()->Add(rectangle);
    graph->set_ZIndex(zIndex);
    page->get_Paragraphs()->Add(graph);
}

void ControlZOrderOfRectangle(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(375, 300);
    page->get_PageInfo()->get_Margin()->set_Left(0);
    page->get_PageInfo()->get_Margin()->set_Top(0);

    addRectangleToPage(page, 50, 40, 60, 40, Color::get_Red(), 2);
    addRectangleToPage(page, 20, 20, 30, 30, Color::get_Blue(), 1);
    addRectangleToPage(page, 40, 40, 60, 30, Color::get_Green(), 0);

    document->Save(outputFile);
}
```
