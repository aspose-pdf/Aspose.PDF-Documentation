---
title: Tambahkan stempel halaman PDF di C++
linktitle: Stempel Halaman
type: docs
weight: 130
url: /id/cpp/page-stamps-in-the-pdf-file/
description: Gunakan halaman pertama PDF lain sebagai stempel latar belakang pada halaman pertama PDF target menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Overlay Halaman PDF Sumber sebagai Latar Belakang di C++
Abstract: Pelajari cara menggunakan PdfPageStamp untuk meng-overlay halaman pertama PDF lain pada halaman pertama dokumen target menggunakan Aspose.PDF for C++. Stempel ini menggunakan mode latar belakang dan menambahkan konten halaman tanpa memasukkan halaman baru.
---

Gunakan halaman pertama PDF lain sebagai stempel latar belakang pada halaman pertama PDF target menggunakan Aspose.PDF for C++.

## Cap selembar dari PDF lain

Kedua dokumen PDF harus berisi setidaknya satu halaman. Ini menumpuk konten halaman di atas konten halaman yang ada, bukan menambahkan halaman baru ke dokumen target.

1. Buka file PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) dari file pageStampFile dan nomor halaman sumber 1.
1. Aktifkan mode latar belakang.
1. Panggil [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) pada halaman target 1.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
