---
title: Ekstraksi teks berbasis wilayah dalam C++
linktitle: Ekstraksi Berbasis Wilayah
type: docs
weight: 20
url: /id/cpp/region-based-extraction/
description: Ekstraksi teks dari persegi panjang halaman dan contoh pemeriksaan geometri paragraf yang diberikan menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekstraksi Teks PDF di Dalam Persegi Panjang Halaman dalam C++
Abstract: Pelajari cara membatasi ekstraksi teks PDF ke sebuah persegi panjang pada halaman terpilih dengan Aspose.PDF for C++. Konfigurasikan TextSearchOptions dan LimitToPageBounds, lalu gunakan TextAbsorber untuk menulis teks wilayah tersebut ke dalam berkas.
---

## Ekstraksi teks dari sebuah persegi panjang

Batas ekstraksi hanya pada wilayah yang diberikan pada halaman yang dipilih.

Berikan nomor halaman yang valid dan persegi panjang dalam sistem koordinat halaman.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) dan [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) menggunakan [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/). yang diberikan.
1. Aktifkan LimitToPageBounds dan tetapkan opsi pencarian.
1. Pilih pageNumber dan panggil Accept() dengan absorber.
1. Tulis teks yang diekstraksi ke file keluaran.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
