---
title: Ekstrak gambar dari PDF dalam C++
linktitle: Ekstrak Gambar dari PDF
type: docs
weight: 20
url: /id/cpp/extract-images-from-the-pdf-file/
description: Simpan sumber daya gambar yang disematkan dari halaman PDF sebagai JPEG menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Simpan Gambar PDF yang Disematkan sebagai JPEG dalam C++
Abstract: Pelajari cara mengakses sumber daya gambar pertama pada halaman PDF pertama menggunakan Aspose.PDF for C++. Contoh ini menyimpan XImage tersebut ke aliran keluaran menggunakan pengodean JPEG.
---

Simpan sumber daya gambar yang disematkan dari halaman PDF sebagai JPEG menggunakan Aspose.PDF for C++.

## Mengekstrak gambar pertama dari halaman 1

Ekspor satu gambar dari kumpulan sumber daya halaman pertama.

Masukan harus memiliki halaman 1 dan setidaknya satu sumber daya gambar di dalamnya. Contoh tidak mengulangi semua gambar.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih halaman 1 dan ambil sumber daya [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) pertamanya.
1. Buka arus keluaran yang dapat ditulis.
1. Simpan gambar menggunakan pengodean JPEG.
1. Tutup aliran (stream).

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
