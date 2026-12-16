---
title: Hapus artifacts watermark PDF dalam C++
linktitle: Hapus Watermark
type: docs
weight: 90
url: /id/cpp/remove-watermarks/
description: Hapus hanya artifacts watermark paginasi dari halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Artifacts Watermark Paginasi PDF dalam C++
Abstract: Saring artifacts halaman pertama berdasarkan tipe Paginasi dan subtye Watermark, lalu hapus entri yang cocok. Watermark yang direpresentasikan sebagai teks biasa, gambar, atau anotasi tetap berada di dalam dokumen.
---

Contoh ini hanya menghapus artifacts dengan tipe Paginasi dan subtye Watermark pada halaman pertama. Watermark yang terlihat yang disimpan sebagai teks halaman biasa, gambar, atau anotasi tetap ada di PDF. Contoh ini tidak memindai atau memodifikasi artifacts pada halaman lainnya.

Input PDF harus berisi setidaknya satu halaman. Konfigurasikan SDK Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan PDF.

## Menghapus artifak tanda air

Periksa baik Type maupun Subtype sebelum menghapus setiap artifak yang cocok pada halaman pertama. Iterasi mundur menghindari pengabaian entri setelah penghapusan.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan koleksi halaman pertama [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Iterasi mundur dari [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) hingga indeks 1.
1. Periksa [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) untuk Pagination dan [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) untuk Watermark.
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


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Topik artefak terkait

- [Tambahkan Watermarks](/pdf/id/cpp/add-watermarks/)
- [Ekstrak Detail Watermark](/pdf/id/cpp/extract-watermarks/)
- [Bekerja dengan Artifak PDF](/pdf/id/cpp/artifacts/)
