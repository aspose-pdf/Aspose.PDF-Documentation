---
title: Mengoptimalkan dokumen PDF dalam C++
linktitle: Mengoptimalkan dokumen PDF
type: docs
weight: 50
url: /id/cpp/optimize-pdf/
description: Mengoptimalkan sumber daya PDF, memadatkan gambar, menghapus data yang tidak terpakai, meratakan konten interaktif, dan mengonversi halaman ke skala abu-abu menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memadatkan Gambar PDF dan Menghapus Sumber Daya yang Tidak Terpakai dalam C++
Abstract: Pelajari cara mengoptimalkan sumber daya PDF, memadatkan gambar, serta menghapus data yang tidak terpakai atau ganda menggunakan Aspose.PDF for C++. Contoh tambahan meliputi meratakan konten interaktif dan mengonversi halaman ke skala abu-abu; hasil ukuran file bergantung pada PDF input.
---

Optimalkan sumber daya PDF, kompres gambar, hapus data yang tidak terpakai, ratakan konten interaktif, dan ubah halaman menjadi skala abu-abu menggunakan Aspose.PDF for C++.

## Laporkan ukuran file masukan dan keluaran

Contoh-contoh yang membandingkan ukuran file mendefinisikan `PrintOptimizationFileSizes` dalam potongan kodenya. Repositori sampel juga menyediakan helper mandiri berikut. Hasil optimasi bergantung pada PDF; file keluaran dapat berukuran sama atau bahkan lebih besar.

1. Baca ukuran file masukan sebelum memodifikasi PDF.
1. Baca ukuran file keluaran yang disimpan.
1. Cetak kedua ukuran untuk perbandingan.

```cpp
#pragma once

#include <cstdint>
#include <system/console.h>
#include <system/io/file_info.h>
#include <system/string.h>

inline void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}
```

## Optimalkan untuk tampilan web

Optimalisasi web berbeda dari pengurangan sumber daya dan tidak menjamin ukuran file yang lebih kecil.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF sebagai.
1. Panggil [Optimize()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimize/) untuk mengatur PDF agar dapat diakses melalui web.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output menggunakan PrintOptimizationFileSizes().

Contoh sumber: `optimize-document-01.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

#include <system/io/file_info.h>
#include <system/console.h>

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}


void OptimizePdf(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    document->Optimize();
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Optimalkan sumber daya dengan pengaturan default

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) menggunakan pengaturan bawaannya.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <system/io/file_info.h>
#include <system/console.h>


using namespace System;
using namespace Aspose::Pdf;

inline void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void ReduceSizePdf(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    document->OptimizeResources();
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Kompres gambar

Kompresi gambar dapat mengurangi kualitas visual. Tinjau hasilnya sebelum memilih pengaturan kualitas.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/).
1. Aktifkan CompressImages dan atur ImageQuality menjadi 50 melalui [ImageCompressionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/imagecompressionoptions/).
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) dengan opsi-opsi.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <Aspose.PDF.Cpp/Optimization/ImageCompressionOptions.h>
#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void ShrinkingOrCompressingAllImages(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->get_ImageCompressionOptions()->set_CompressImages(true);
    options->get_ImageCompressionOptions()->set_ImageQuality(50);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Menghapus objek yang tidak digunakan

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) dan aktifkan RemoveUnusedObjects.
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) dengan opsi-opsi.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void RemovingUnusedObjects(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_RemoveUnusedObjects(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Menghapus stream yang tidak digunakan

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) dan aktifkan RemoveUnusedStreams.
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) dengan opsi-opsi.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>

#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void RemovingUnusedStreams(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_RemoveUnusedStreams(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Tautkan stream ganda

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) dan aktifkan LinkDuplicateStreams.
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) dengan opsi-opsi.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void LinkingDuplicateStreams(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_LinkDuplicateStreams(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Hilangkan penyematan font

Menghapus font yang disematkan membuat rendering bergantung pada font yang tersedia bagi penampil dan dapat memengaruhi tampilan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) dan aktifkan UnembedFonts.
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) dengan opsi.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>

#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void UnembedFonts(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_UnembedFonts(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Meratakan anotasi

Iterasi terbalik mempertimbangkan penghapusan anotasi selama pelurusan.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Telusuri anotasi dalam urutan terbalik dan panggil [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) pada masing-masing anotasi.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>

#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void FlattenAnnotations(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages()) {
        auto annotations = page->get_Annotations();
        // Flatten removes annotations, so visit the collection in reverse.
        for (int index = annotations->get_Count(); index >= 1; --index) {
            annotations->idx_get(index)->Flatten();
        }
    }
    document->Save(outputFile);
}
```

## Ratakan bidang formulir

Bidang yang diratakan tidak lagi menyediakan input formulir interaktif.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan formulir dokumen dan ambil tangkapan layar bidang-bidangnya.
1. Panggil [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/) pada setiap field dalam snapshot.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Cetak ukuran input dan output.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;

#include <system/io/file_info.h>
#include <system/console.h>

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void FlattenForms(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();
    if (form != nullptr) {
        // Snapshot the fields before Flatten changes the form collection.
        auto fields = form->get_Fields();
        for (auto& field : fields) {
            field->Flatten();
        }
    }
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Mengonversi halaman ke grayscale

Konversi skala abu-abu mengubah warna halaman; pengurangan ukuran file tergantung pada inputnya.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) dan panggil [MakeGrayscale()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfFromRgbColorspaceToGrayscale(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& page : document->get_Pages()) {
        page->MakeGrayscale();
    }
    document->Save(outputFile);
}
```

## Menggunakan encoding gambar Flate

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/).
1. Setel properti [ImageCompressionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/imagecompressionoptions/) Encoding ke ImageEncoding::Flate.
1. Panggil [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) dengan opsi-opsi.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <Aspose.PDF.Cpp/Optimization/ImageCompressionOptions.h>
#include <Aspose.PDF.Cpp/Optimization/ImageEncoding.h>

using namespace System;
using namespace Aspose::Pdf;

void UsingFlatedecodeCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->get_ImageCompressionOptions()->set_Encoding(Optimization::ImageEncoding::Flate);
    document->OptimizeResources(options);
    document->Save(outputFile);
}
```
