---
title: Hitung artefak paginasi PDF di C++
linktitle: Menghitung Artefak
type: docs
weight: 40
url: /id/cpp/counting-artifacts/
description: Hitung artefak paginasi berupa tanda air, latar belakang, header, dan footer pada halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hitung Artefak Paginasi PDF Berdasarkan Subtipe di C++
Abstract: Filter koleksi artefak halaman pertama menjadi entri Paginasi dan hitung empat subtipe standar. Fungsi ini mencetak nol untuk subtipe yang tidak ada dan tidak memodifikasi atau menyimpan PDF.
---

Periksa koleksi artefak halaman pertama dan hitung subtipe Watermark, Background, Header, dan Footer. Jenis dan subtipe artefak lain diabaikan.

Masukan PDF harus berisi setidaknya satu halaman. Konfigurasikan SDK Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan PDF.

## Hitung artefak paginasi berdasarkan subtipe

Inisialisasi empat penghitung, lewati artefak yang tipenya bukan Pagination, dan tambahkan penghitung untuk setiap subtipe yang dikenali. Cetak jumlahnya tanpa menyimpan PDF yang telah dimodifikasi.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Periksa [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) dan lewati artefak yang bukan Pagination.
1. Aktifkan [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) untuk menghitung Watermark, Background, Header, dan Footer.
1. Cetak keempat penghitung tersebut.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## Topik artefak terkait

- [Ekstrak Detail Watermark](/pdf/id/cpp/extract-watermarks/)
- [Hapus Watermark](/pdf/id/cpp/remove-watermarks/)
- [Hapus Background](/pdf/id/cpp/remove-backgrounds/)
- [Hapus Header dan Footer](/pdf/id/cpp/remove-headers-footers/)
- [Bekerja dengan Artifact PDF](/pdf/id/cpp/artifacts/)
