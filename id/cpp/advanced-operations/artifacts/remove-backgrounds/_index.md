---
title: Hapus artifact latar belakang PDF di C++
linktitle: Hapus Latar Belakang
type: docs
weight: 80
url: /id/cpp/remove-backgrounds/
description: Hapus artifact paginasi latar belakang dari halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Artifact Paginasi Latar Belakang di C++
Abstract: Hapus artifact yang diklasifikasikan sebagai Paginasi dan Latar Belakang dari halaman 1. Contoh ini melakukan iterasi mundur melalui koleksi artifact sebelum menyimpan dokumen.
---

Contoh ini hanya memproses halaman pertama dan menghapus artifact yang jenisnya Paginasi dan subtipesnya Latar Belakang. Konten yang menyerupai latar belakang yang disimpan sebagai teks halaman biasa, gambar, atau anotasi berada di luar filter ini.

Input PDF harus berisi setidaknya satu halaman. Konfigurasikan Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh yang menyimpan PDF.

## Menghapus artefak latar belakang

Hapus artefak Penomoran dengan subjenis Latar Belakang dari halaman 1. Iterasi terbalik menghindari pengabaian item ketika koleksi membesar.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan koleksi halaman pertama [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Iterasi mundur dari [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) hingga indeks 1.
1. Periksa [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) untuk Pagination dan [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) untuk Background.
1. Hapus kecocokan dengan [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Topik artefak terkait

- [Tambahkan Background](/pdf/id/cpp/add-backgrounds/)
- [Bekerja dengan Artefak PDF](/pdf/id/cpp/artifacts/)
