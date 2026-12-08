---
title: Potong halaman PDF di C++
linktitle: Potong Halaman
type: docs
weight: 40
url: /id/cpp/crop-pages/
description: Ubah kotak halaman PDF atau potong halaman pertama hingga posisi gambar pertama yang terdeteksi menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Tetapkan Kotak Halaman PDF dan Potong hingga Batas Gambar di C++
Abstract: Pelajari cara mengubah kotak halaman PDF menjadi persegi panjang yang ditentukan dengan Aspose.PDF for C++. Contoh lain memotong halaman pertama hingga batas posisi gambar pertama yang terdeteksi.
---

Ubah kotak halaman PDF atau potong halaman pertama hingga batas posisi gambar pertama yang terdeteksi menggunakan Aspose.PDF for C++.

## Setel kotak halaman ke bentuk persegi panjang

Contoh ini meninggalkan MediaBox tidak berubah. Perubahan kotak halaman memengaruhi wilayah yang terlihat atau hasil produksi, dan tidak menghapus konten di luar kotak.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) menggunakan koordinat yang diberikan.
1. Setel CropBox, TrimBox, ArtBox, dan BleedBox pada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). pertama.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## Potong hingga penempatan gambar pertama

Ini memotong hanya hingga penempatan gambar pertama; tidak menghitung kotak pembatas untuk seluruh teks, gambar, atau konten lainnya.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) dan proses halaman 1.
1. Jika penempatan gambar tersedia, tetapkan perseginya ke [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox pertama.
1. Jika tidak, cetak bahwa tidak ada gambar yang ditemukan.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
