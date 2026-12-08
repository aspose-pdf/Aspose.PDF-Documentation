---
title: Hapus halaman PDF dalam C++
linktitle: Hapus Halaman
type: docs
weight: 50
url: /id/cpp/delete-pages/
description: Hapus satu halaman atau sekumpulan halaman yang dipilih dari dokumen PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Satu Halaman atau Beberapa Halaman dari PDF dalam C++
Abstract: Pelajari cara menghapus satu halaman PDF atau sekumpulan halaman yang dipilih menggunakan Aspose.PDF for C++. Simpan dokumen yang telah dimodifikasi setelah menghapus halaman-halaman yang ditentukan.
---

Hapus satu halaman atau sekumpulan halaman yang dipilih dari dokumen PDF menggunakan Aspose.PDF for C++.

## Menghapus satu halaman

PDF input harus berisi halaman 2.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) pada [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) untuk halaman 2.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## Menghapus beberapa halaman

Input PDF harus berisi setidaknya empat halaman.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat larik yang berisi nomor halaman 2, 3, dan 4.
1. Kirimkan larik tersebut ke [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) pada [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
