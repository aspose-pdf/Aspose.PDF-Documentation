---
title: Memutar halaman PDF dalam C++
linktitle: Memutar Halaman
type: docs
weight: 90
url: /id/cpp/rotate-pages/
description: Atur rotasi setiap halaman PDF menjadi 90 derajat menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Atur Setiap Halaman PDF ke Rotasi 90 Derajat dalam C++
Abstract: Pelajari cara mengiterasi dokumen PDF dan mengatur rotasi setiap halaman dengan Aspose.PDF for C++. Contoh ini memberikan rotasi 90 derajat pada setiap halaman dan menyimpan hasilnya.
---

Atur rotasi setiap halaman PDF menjadi 90 derajat menggunakan Aspose.PDF for C++.

## Mengatur semua halaman dengan rotasi 90 derajat

Contoh ini menetapkan nilai rotasi absolut sebesar 90 derajat, bukan menambahkan 90 derajat ke rotasi yang ada.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lakukan iterasi pada setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Atur Rotate menjadi on90 dari [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
