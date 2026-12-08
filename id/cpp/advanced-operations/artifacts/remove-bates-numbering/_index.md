---
title: Hapus penomoran Bates PDF pada C++
linktitle: Hapus Penomoran Bates
type: docs
weight: 100
url: /id/cpp/remove-bates-numbering/
description: Hapus penomoran Bates dari koleksi halaman dokumen menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Pengidentifikasi Bates dari Halaman PDF dalam C++
Abstract: Tetapkan seluruh halaman dokumen ke PageCollectionExtensions::DeleteBatesNumbering dan simpan hasilnya. Operasi ini menargetkan penomoran Bates, bukan teks nomor halaman apa pun.
---

Tetapkan seluruh koleksi halaman dokumen ke DeleteBatesNumbering(). Berbeda dengan contoh artefak halaman pertama, fungsi ini memproses penomoran Bates di seluruh dokumen.

Konfigurasi SDK dan pilih jalur output yang dapat ditulis.

## Menghapus penomoran Bates

Hapus penomoran Bates melalui metode ekstensi koleksi halaman.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Kirimkan halaman dokumen ke [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## Topik artefak terkait

- [Tambahkan Penomoran Bates](/pdf/id/cpp/add-bates-numbering/)
- [Gunakan PDF Artefak](/pdf/id/cpp/artifacts/)
