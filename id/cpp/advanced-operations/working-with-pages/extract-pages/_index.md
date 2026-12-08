---
title: Ekstrak halaman PDF dalam C++
linktitle: Ekstrak Halaman
type: docs
weight: 60
url: /id/cpp/extract-pages/
description: Salin halaman PDF yang dipilih ke dalam dokumen baru sambil mempertahankan file masukan menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Salin Halaman PDF yang Dipilih ke Dokumen Terpisah dalam C++
Abstract: Pelajari cara mengekstrak satu atau beberapa halaman PDF ke dalam dokumen baru dengan Aspose.PDF for C++. Contoh-contoh tersebut menyalin halaman yang dipilih sambil mempertahankan file masukan.
---

Salin halaman PDF yang dipilih ke dalam dokumen baru sambil mempertahankan file masukan menggunakan Aspose.PDF for C++.

## Mengekstrak satu halaman

PDF input harus berisi halaman 2. Dokumen sumber tidak dimodifikasi.

1. Buka PDF input dan buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). output.
1. Panggil [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) untuk menyalin halaman 2 ke dalam dokumen output.
1. Simpan output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## Mengekstrak beberapa halaman

Masukan PDF harus berisi setidaknya tiga halaman.

1. Buka PDF masukan dan buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). keluaran.
1. Buat sebuah larik yang berisi nomor halaman 2 dan 3.
1. Panggil [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) untuk setiap halaman yang dipilih berdasarkan urutan yang diberikan.
1. Simpan hasil keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
