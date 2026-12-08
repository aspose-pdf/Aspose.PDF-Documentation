---
title: Pindahkan halaman PDF di C++
linktitle: Pindahkan Halaman
type: docs
weight: 80
url: /id/cpp/move-pages/
description: Pindahkan halaman ke PDF baru atau pindahkan satu halaman ke akhir dokumen aslinya menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transfer Halaman PDF dan Urutkan Kembali Dokumen di C++
Abstract: Pelajari cara memindahkan satu atau beberapa halaman ke dalam PDF baru dengan Aspose.PDF for C++. Contoh lain memindahkan halaman kedua ke akhir dokumen aslinya.
---

Pindahkan halaman ke PDF baru atau pindahkan satu halaman ke akhir dokumen aslinya menggunakan Aspose.PDF for C++.

## Memindahkan satu halaman ke dokumen baru

Berikan jalur sourceOutputFile dan outputFile yang berbeda. Input harus berisi halaman 2.

1. Buka input PDF dan buat tujuan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) untuk menyalin halaman 2 ke tujuan.
1. Panggil [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) untuk menghapus halaman 2 dari sumber.
1. Simpan sumber dan tujuan yang telah dimodifikasi ke jalur terpisah dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)..

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## Memindahkan beberapa halaman ke dokumen baru

Gunakan PDF dengan setidaknya dua halaman dan jalur keluaran yang berbeda.

1. Buka input PDF dan buat tujuan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Salin halaman 1 dan 2 ke tujuan menggunakan [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Simpan tujuan dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Berikan array halaman yang dipilih ke [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) pada sumber.
1. Simpan sumber yang dimodifikasi ke sourceOutputFile dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## Memindahkan halaman 2 ke akhir

Contoh ini memindahkan halaman 2 ke akhir; tidak menerima posisi tujuan yang sembarangan.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan salinan halaman 2 menggunakan [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Hapus halaman 2 yang asli dengan [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
