---
title: Menambahkan gambar ke PDF dalam C++
linktitle: Tambahkan Gambar
type: docs
weight: 10
url: /id/cpp/add-image-to-existing-pdf-file/
description: Buat PDF yang berisi gambar menggunakan persegi panjang halaman, operator menggambar, kompresi Flate, atau teks alternatif dengan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Masukkan Gambar ke dalam Halaman PDF Baru dengan C++
Abstract: Pelajari cara membuat halaman PDF yang berisi gambar menggunakan Aspose.PDF for C++. Contoh-contoh tersebut menggunakan persegi panjang halaman, operator menggambar, kompresi Flate, serta upaya pemberian teks alternatif.
---

Buat PDF yang berisi gambar menggunakan persegi panjang halaman, operator menggambar, kompresi Flate, atau teks alternatif dengan Aspose.PDF for C++.

## Menambahkan gambar ke halaman baru

Pada keempat contoh ini, inputFile adalah file gambar dan output adalah sebuah PDF yang baru dibuat.

1. Buat sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman.
1. Tentukan sebuah [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) dengan koordinat (20, 730, 120, 830).
1. Panggil [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) dengan jalur gambar masukan dan persegi panjang.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## Gambarlah sebuah gambar menggunakan operator PDF

Matriks menskala gambar ke lebar halaman dan memusatkannya secara vertikal. Gambar yang tinggi dapat melebihi batas halaman.

1. Buatlah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan buka aliran gambar masukan.
1. Tambahkan sebuah halaman dan atur ukurannya menjadi 842 kali 595 poin.
1. Tambahkan aliran ke [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) dan simpan nama sumber daya yang dikembalikan.
1. Hitung tinggi gambar setinggi lebar halaman berdasarkan rasio aspek piksel [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Tambahkan operator [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), dan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) ke konten halaman.
1. Tutup arus gambar.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Menambahkan gambar dengan kompresi Flate

Matriks persegi tetap dapat mengubah rasio aspek yang ditampilkan dari sebuah gambar non-persegi.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), buka arus gambar, dan tambahkan halaman.
1. Tambahkan gambar ke [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) dengan [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) diatur ke Flate.
1. Tambahkan [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) dan [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) yang menskala gambar menjadi 600 x 600 poin.
1. Gambarkan sumber daya bernama tersebut dengan [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) dan pulihkan keadaan grafis dengan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Tutup arus gambar.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Menambahkan teks alternatif ke sebuah gambar

Contoh ini mencoba mengatur teks alternatif dan melaporkan apakah operasi tersebut berhasil. Contoh ini tidak memvalidasi kepatuhan terhadap PDF/UA. Gunakan versi SDK yang menyediakan TrySetAlternativeText().

1. Buatlah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan halaman berukuran 842 kali 595 poin.
1. Panggil [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) menggunakan sebuah persegi panjang yang mencakup seluruh halaman.
1. Pilih sumber daya [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) pertama dan panggil [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) dengan deskripsi serta halaman.
1. Cetak tanda keberhasilan yang dikembalikan.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
