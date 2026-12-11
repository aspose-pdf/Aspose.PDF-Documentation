---
title: Ekstrak gambar dari PDF dalam C++
linktitle: Ekstrak Gambar
type: docs
weight: 30
url: /id/cpp/extract-images-from-pdf-file/
description: Simpan gambar PDF yang disematkan, ekstrak gambar whose penempatannya terletak dalam suatu wilayah, dan baca teks alternatif gambar menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor Gambar PDF dan Baca Teks Alternatif dalam C++
Abstract: Pelajari cara menyimpan gambar PDF yang disematkan dan menyaring penempatan gambar berdasarkan wilayah halaman menggunakan Aspose.PDF for C++. Contoh terpisah membaca teks alternatif dan mencetak item pertama yang dikembalikan untuk setiap penempatan yang terdeteksi.
---

Simpan gambar PDF yang disematkan, ekstrak gambar whose penempatannya terletak dalam suatu wilayah, dan baca teks alternatif gambar menggunakan Aspose.PDF for C++.

## Menyimpan gambar pertama

Masukan harus mengandung setidaknya satu sumber daya gambar di halaman 1. Ini mengekspor gambar yang disematkan, bukan halaman yang dirender.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat stream file keluaran.
1. Pilih sumber daya [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) pertama di halaman 1.
1. Panggil [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) pada gambar dengan stream keluaran.
1. Tutup aliran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## Mengekstrak gambar yang ditempatkan di dalam wilayah

Sebagai contoh, image_index.jpg menjadi image_1.jpg, image_2.jpg, dan seterusnya. Fungsi ini memfilter penempatan berdasarkan persegi panjangnya dan mengekspor gambar tersisip secara utuh; fungsi ini tidak memotong piksel gambar sesuai wilayah.

1. Memerlukan nama file output yang mengandung indeks teks literal.
1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Kunjungi halaman 1 dengan [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Buat wilayah [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) dari (0, 0) hingga (590, 590).
1. Periksa apakah kedua sudut penempatan kiri bawah dan kanan atas terdapat di dalam wilayah tersebut.
1. Untuk setiap [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/), yang cocok, simpan [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)-nya ke aliran keluaran bernomor.
1. Tutup setiap aliran keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## Membaca teks alternatif gambar

Parameter outputFile tidak digunakan: fungsi ini menulis ke konsol. Fungsi ini hanya mencetak item teks alternatif pertama yang dikembalikan untuk setiap penempatan. Gunakan versi SDK yang menyediakan GetAlternativeText().

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Kunjungi halaman 1 dengan [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Iterasi melalui objek [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) yang terdeteksi.
1. Panggil [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) pada setiap [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) dengan halaman.
1. Cetak item pertama yang dikembalikan, atau string kosong jika tidak ada yang dikembalikan.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
