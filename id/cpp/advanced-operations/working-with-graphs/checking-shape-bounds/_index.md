---
title: Memeriksa batas bentuk PDF pada pemeriksaan batas dalam C++
linktitle: Periksa Batas Bentuk
type: docs
weight: 70
url: /id/cpp/checking-shape-bounds/
description: Tinjau contoh yang dinonaktifkan yang diberikan untuk memeriksa apakah suatu bentuk muat di dalam grafik PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Tinjau Validasi Batas Bentuk Grafik dalam C++
Abstract: Memeriksa bagaimana sumber yang diberikan akan mengaktifkan pemeriksaan batas dan menangkap pengecualian ketika menambahkan persegi panjang dengan Aspose.PDF for C++. Alur kerja pemeriksaan batas telah dikomentari dan tidak dieksekusi oleh fungsi sebagaimana disediakan.
---

## Pemeriksaan batas: contoh sumber yang dinonaktifkan

Pembuatan halaman, pengaturan grafik, dan pemeriksaan batas terletak di dalam komentar blok. Fungsi aktif tidak melakukan pemeriksaan batas atau penambahan halaman secara eksplisit.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Periksa pengaturan yang dikomentari untuk [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/). berukuran 100x100
1. Tinjau gambar [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) yang diposisikan pada x = -1
1. Periksa pemanggilan UpdateBoundsCheckMode() dengan ThrowExceptionIfDoesNotFit.
1. Tinjau penambahan bentuk dan penanganan System::Exception.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckMode.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/exceptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CheckShapeBounds(String outputFile)
{
    auto document = MakeObject<Document>();
    /*auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 100.0);
    graph->set_Top(10);
    graph->set_Left(15);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1, Color::get_Black()));
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(-1, 0, 50, 50);
    rectangle->get_GraphInfo()->set_FillColor(Color::get_Tomato());
    try
    {
        graph->get_Shapes()->UpdateBoundsCheckMode(BoundsCheckMode::ThrowExceptionIfDoesNotFit);
        graph->get_Shapes()->Add(rectangle);
    }
    catch (const System::Exception &ex)
    {
        std::cout << ex->get_Message() << std::endl;
    }*/

    document->Save(outputFile);
}
```
