---
title: Ekspor detail tanda air PDF di C++
linktitle: Ekspor Detail Tanda Air
type: docs
weight: 50
url: /id/cpp/extract-watermarks/
description: Baca teks dan persegi panjang dari artefak halaman tanda air pada halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Periksa Teks dan Batas Tanda Air PDF di C++
Abstract: Baca properti artefak tanda air pada halaman pertama PDF. Contoh ini mencetak teks dan persegi batas untuk artefak Pagination dengan subjenis Tanda Air.
---

Contoh ini hanya memeriksa halaman 1. Contoh ini mencetak properti artefak tanda air yang cocok, bukan mengekspor gambar tanda air atau membuat PDF terpisah.

Masukan PDF harus berisi setidaknya satu halaman. Konfigurasikan Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan PDF.

## Membaca teks dan batas tanda air

Cetak teks dan batas untuk artefak paginasi halaman pertama yang cocok. Filter hanya memilih subjenis Tanda Air.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) pada halaman pertama.
1. Filter menggunakan [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) dan [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
1. Cetak [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) dan [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## Topik artefak terkait

- [Tambahkan Tanda Air](/pdf/id/cpp/add-watermarks/)
- [Hapus Tanda Air](/pdf/id/cpp/remove-watermarks/)
- [Bekerja dengan Artefak PDF](/pdf/id/cpp/artifacts/)
