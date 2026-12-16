---
title: Memeriksa gambar dalam PDF di C++
linktitle: Mendapatkan dan Mencari Gambar
type: docs
weight: 50
url: /id/cpp/search-and-get-images-from-pdf-document/
description: Memeriksa dimensi penempatan gambar, koordinat, resolusi, tipe warna, dan transformasi penggambaran pada halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membaca Geometri Gambar, Resolusi, dan Tipe Warna PDF di C++
Abstract: Pelajari cara memeriksa koordinat penempatan gambar, dimensi, resolusi, dan tipe warna menggunakan Aspose.PDF for C++. Contoh-contoh tersebut juga melacak matriks penggambaran untuk menghitung ukuran gambar yang ditampilkan dan resolusi efektif pada halaman pertama.
---

Memeriksa dimensi penempatan gambar, koordinat, resolusi, tipe warna, dan transformasi penggambaran pada halaman pertama PDF menggunakan Aspose.PDF for C++.

## Membaca parameter penempatan gambar

Dimensi dan koordinat penempatan dinyatakan dalam titik PDF, bukan piksel gambar sumber. Parameter outputFile tidak digunakan; hasilnya ditulis ke konsol.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka halaman 1 dengan [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Lakukan iterasi pada setiap [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Baca lebar, tinggi, dan koordinat kiri-bawah [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) penempatan.
1. Baca resolusi horizontal dan vertikal serta cetak hasilnya.

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## Hitung jenis warna penempatan gambar

Ini menghitung penempatan yang terdeteksi, sehingga satu sumber daya gambar dapat dihitung lebih dari sekali. Hasil BlackAndWhite dan Undefined disertakan dalam total tetapi tidak dalam penghitung kategori mana pun. Parameter outputFile tidak digunakan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka halaman 1 dengan [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Baca [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) dari setiap penempatan [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Hitung nilai [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) Grayscale dan Rgb.
1. Cetak jumlah tempat total dan jumlah dua kategori.

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## Periksa matriks gambar dan resolusi efektif

Contoh ini memeriksa panggilan gambar langsung dalam stream konten halaman pertama. Contoh ini tidak secara rekursif menelusuri Form XObjects atau melaporkan gambar inline. Parameter outputFile tidak digunakan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih halaman 1 dan ambil [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).-nya.
1. Inisialisasi tumpukan dengan identitas [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. Lacak operator [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) dan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) serta terapkan transformasi [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/).
1. Untuk setiap operator [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) yang menamai sumber daya gambar, hitung lebar dan tinggi tampilan dari matriks.
1. Lewati hasil berukuran nol dan hitung resolusi sebagai ukuran piksel dikali 72 lalu dibagi dengan ukuran tampilan.
1. Cetak nama sumber daya, ukuran tampilan, dan resolusi efektif.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
