---
title: Hapus artefak header dan footer PDF pada C++
linktitle: Hapus Header dan Footer
type: docs
weight: 110
url: /id/cpp/remove-headers-footers/
description: Hapus artefak penomoran halaman dari halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Artefak Penomoran Halaman Header dan Footer PDF dalam C++
Abstract: Hapus artefak kelas Penomoran Halaman dengan subjenis Header atau Footer pada halaman pertama. Contoh ini mempertahankan klasifikasi artefak lain serta konten halaman biasa.
---

Contoh ini hanya memproses halaman 1 dan menghapus artefak Penomoran Halaman dengan subjenis Header atau Footer. Teks, gambar, atau anotasi yang hanya tampak seperti header atau footer tidak akan dipilih oleh filter ini.

Masukan PDF harus berisi setidaknya satu halaman. Konfigurasikan SDK Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan PDF.

## Menghapus artefak header dan footer

Hapus kedua artefak paginasi header dan footer dari halaman pertama. Jenis artefak dan subjenis lainnya dibiarkan dalam koleksi.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan koleksi halaman pertama [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Iterasi mundur dari [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) hingga indeks 1.
1. Periksa [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) untuk Pagination dan [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) untuk Header atau Footer.
1. Hapus kecocokan dengan [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Topik artefak terkait

- [Tambahkan Header dan Footer](/pdf/id/cpp/artifacts-header-footer/)
- [Bekerja dengan Artefak PDF](/pdf/id/cpp/artifacts/)
