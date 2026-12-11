---
title: Bandingkan dokumen PDF di C++
linktitle: Bandingkan PDF
type: docs
weight: 130
url: /id/cpp/compare-pdf-documents/
description: Bandingkan halaman dan seluruh dokumen PDF di C++ dengan output PDF sebelah-menyebelah, laporan grafis, dan citra perbandingan PNG.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Temukan Perbedaan Halaman dan Dokumen PDF di C++
Abstract: Pelajari cara membandingkan halaman terpilih atau seluruh dokumen PDF dengan Aspose.PDF for C++. Gunakan perbandingan sebelah-menyebelah, laporan grafis PDF, dan citra PNG untuk meninjau perbedaan.
---

Aspose.PDF for C++ menyediakan API untuk membandingkan halaman PDF terpilih atau seluruh dokumen. Gunakan [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) untuk pasangan halaman yang ditandai dan [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) untuk perbedaan berbasis citra dan laporan grafis PDF.

Contoh berikut menerima jalur berkas masukan dan keluaran. Konfigurasikan proyek Anda untuk menyertakan dan menghubungkan Aspose.PDF bagi C++ dan buat direktori keluaran sebelum menjalankan fungsi-fungsinya.

## Membandingkan halaman dan ekspor citra perbedaan

Ekspor perbedaan grafis antara halaman pertama dari setiap PDF masukan sebagai citra PNG. Contoh ini juga menyimpan citra tujuan yang direkonstruksi.

1. Buka kedua PDF masukan sebagai objek [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) dan pilih halaman 1 dari masing-masing dokumen.
1. Panggil [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) untuk memperoleh objek [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Buat gambar perbedaan menggunakan DifferenceToImage(), dengan warna merah untuk perubahan dan putih untuk latar belakang.
1. Simpan gambar perbedaan sebagai PNG.
1. Ambil gambar tujuan dengan GetDestinationImage() dan simpan sebagai PNG.
1. Lepaskan hasil perbandingan menggunakan Dispose().

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## Membandingkan halaman-halaman tertentu secara berdampingan

Bandingkan halaman pertama dari masing-masing PDF dan simpan halaman yang ditandai dalam sebuah PDF output. Kedua dokumen masukan harus memiliki setidaknya satu halaman.

Indeks kumpulan halaman dimulai dari 1. Ubah indeks yang dipilih untuk membandingkan sepasang halaman lainnya. Buka output dalam tampilan dua halaman untuk memeriksa kedua halaman secara berdampingan.

1. Buka kedua PDF masukan sebagai objek [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Aktifkan tanda perubahan tambahan dan atur [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) ke IgnoreSpaces.
1. Pilih halaman 1 dari masing-masing dokumen.
1. Kirimkan halaman yang dipilih, jalur output, dan opsi ke [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## Membandingkan dokumen PDF secara grafis

Hasilkan laporan PDF yang menyoroti perbedaan grafis antara dua dokumen. Konfigurasikan sensitivitas perbandingan, warna penyorotan, dan resolusi rendering sebelum membuat laporan.

1. Buka kedua PDF masukan sebagai objek [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. Atur ambang batas perbandingan menjadi 3,0 persen dan warna penyorotan menjadi biru.
1. Atur resolusi 300 dpi dengan [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
1. Panggil [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) dengan kedua dokumen dan jalur file output.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## Membandingkan seluruh dokumen secara berdampingan

Bandingkan dua file PDF halaman demi halaman dan simpan hasil yang ditandai dalam satu PDF. Output akan menampilkan halaman secara bergantian dari dokumen pertama dan kedua.

1. Buka kedua PDF input sebagai objek [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Aktifkan tanda perubahan tambahan dan atur [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) menjadi IgnoreSpaces.
1. Berikan kedua dokumen, jalur keluaran, dan opsi ke [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. Buka PDF hasil dalam tampilan dua halaman untuk meninjau halaman-halaman yang berpasangan secara berdampingan.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
