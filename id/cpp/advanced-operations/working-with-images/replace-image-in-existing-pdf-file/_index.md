---
title: Mengganti gambar di PDF dalam C++
linktitle: Mengganti Gambar
type: docs
weight: 40
url: /id/cpp/replace-image-in-existing-pdf-file/
description: Mengganti sumber daya gambar atau penempatan gambar pertama yang terdeteksi pada halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memperbarui Sumber Daya dan Penempatan Gambar PDF dalam C++
Abstract: Pelajari cara mengganti sumber daya gambar pertama atau penempatan gambar pertama yang terdeteksi pada halaman PDF dengan Aspose.PDF for C++. Kedua contoh memuat JPEG pengganti dari direktori PDF masukan dan menyimpan dokumen yang diperbarui.
---

Mengganti sumber daya gambar atau penempatan gambar pertama yang terdeteksi pada halaman pertama PDF menggunakan Aspose.PDF for C++.

## Mengganti sumber daya gambar

Masukan harus berisi sumber daya gambar pada indeks 1 di halaman 1. Mengganti sumber daya dapat memengaruhi setiap penempatan yang menggunakan sumber daya tersebut.

1. Buka PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka sample_new.jpg dari direktori PDF input.
1. Pilih [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) halaman pertama dan panggil [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Tutup aliran gambar pengganti.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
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

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## Gantikan penempatan gambar yang pertama terdeteksi

Jika tidak ditemukan penempatan, PDF disimpan tanpa penggantian. Sampel membuka file pengganti sebelum memeriksa penempatan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka sample_new.jpg dari direktori PDF masukan.
1. Kunjungi halaman 1 dengan [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Jika tempat duduk ada, panggil [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) pada [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) pertama dengan stream.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Tutup aliran gambar pengganti.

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
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
