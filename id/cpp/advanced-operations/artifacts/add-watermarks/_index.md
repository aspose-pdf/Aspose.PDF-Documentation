---
title: Tambahkan artefak tanda air PDF di C++
linktitle: Tambahkan Tanda Air
type: docs
weight: 30
url: /id/cpp/add-watermarks/
description: Tambahkan artefak tanda air teks bermatra ke halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Pasang Artefak Tanda Air Teks Bermatra di C++
Abstract: Buat WatermarkArtifact yang berada di tengah dengan teks Arial tebal, rotasi 60 derajat, dan opasitas 0,2. Contoh C++ ini memasangnya di belakang konten halaman pertama.
---

Gunakan `WatermarkArtifact` untuk menambahkan tanda air teks ke halaman 1. Contoh ini menggunakan Arial, jadi pastikan font tersebut tersedia untuk aplikasi.

Masukan PDF harus berisi setidaknya satu halaman. Konfigurasikan Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan PDF.

## Menambahkan tanda air teks

Buat WATERMARK berada di tengah, cetak tebal dengan ukuran font 72 poin Arial, warna teks BlueViolet, rotasi 60 derajat, dan opasitas 0,2. IsBackground menempatkannya di belakang konten halaman.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Konfigurasikan [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) dengan font Arial, ukuran, warna, dan gaya cetak tebal.
1. Buat [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) dan atur teks serta statusnya menggunakan [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. Setel penjajaran horizontal dan vertikal pada [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Setel rotasi, opasitas, dan IsBackground pada [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Tambahkan artefak ke halaman pertama dengan [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Panduan inspeksi dan penghapusan dipindahkan

<a id="read-watermark-text-and-bounds"></a>

Lihat [Ekstrak Detail Watermark](/pdf/id/cpp/extract-watermarks/) untuk operasi ini.

<a id="delete-watermark-artifacts"></a>

Lihat [Hapus Watermark](/pdf/id/cpp/remove-watermarks/) untuk operasi ini.

## Topik artifak terkait

- [Ekstrak Detail Watermark](/pdf/id/cpp/extract-watermarks/)
- [Hapus Watermark](/pdf/id/cpp/remove-watermarks/)
- [Bekerja dengan Artifak PDF](/pdf/id/cpp/artifacts/)
