---
title: Gabungkan file PDF dalam C++
linktitle: Gabungkan file PDF
type: docs
weight: 50
url: /id/cpp/merge-pdf/
description: Gabungkan dua file PDF menjadi satu dokumen dalam C++ dengan menyisipkan halaman menggunakan Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gabungkan Dua Dokumen PDF dengan Menyisipkan Halaman dalam C++
Abstract: Pelajari cara menggabungkan dua file PDF menggunakan Aspose.PDF for C++. Buka kedua dokumen, sisipkan halaman dokumen kedua ke dalam dokumen pertama, lalu simpan PDF yang telah digabung.
---

Gabungkan file PDF yang terkait menjadi satu dokumen dengan menyisipkan koleksi halaman masing-masing.

## Menggabungkan dua dokumen PDF

1. Buka kedua file input sebagai objek [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan halaman dokumen kedua ke dokumen pertama dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
