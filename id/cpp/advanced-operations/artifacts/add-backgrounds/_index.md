---
title: Menambahkan latar belakang PDF dalam C++
linktitle: Menambahkan Latar Belakang
type: docs
weight: 20
url: /id/cpp/add-backgrounds/
description: Menambahkan latar belakang berupa gambar atau warna solid pada halaman pertama PDF dan mengonfigurasi opacity gambar menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membuat Artefak Latar Belakang PDF dalam C++
Abstract: Menambahkan objek BackgroundArtifact ke halaman pertama PDF yang sudah ada. Contoh-contoh tersebut menggunakan stream gambar, menetapkan opacity gambar menjadi 0,5, atau menerapkan warna latar belakang DarkKhaki.
---

Gunakan `BackgroundArtifact` untuk menambahkan gambar atau warna solid di belakang konten halaman. Ketiga contoh tersebut memodifikasi halaman 1. Pastikan stream gambar tetap aktif hingga dokumen disimpan.

Masukan PDF harus berisi setidaknya satu halaman. Konfigurasikan SDK Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan sebuah PDF.

## Menambahkan gambar latar belakang

Buka gambar sebagai aliran dan gunakan sebagai latar belakang halaman pertama.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka imageFile sebagai aliran berkas.
1. Buat sebuah [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. Tetapkan stream dengan [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).
1. Tambahkan artefak ke halaman pertama dengan [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>

void AddBackgroundImageToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
    imageStream->Close();
}
```

## Mengatur opacity citra latar belakang

Tambahkan latar belakang citra dengan opacity 0,5.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka imageFile sebagai stream file dan buat [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. Atur gambarnya dengan [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).
1. Atur opasitas menjadi 0,5 dengan [Artifact::set_Opacity()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/set_opacity/).
1. Tambahkan artefak ke halaman pertama dengan [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>

#include <system/io/file.h>
#include <system/io/file_stream.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundImageWithOpacityToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    artifact->set_Opacity(0.5);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Menambahkan warna latar belakang

Buat latar belakang DarkKhaki menggunakan Warna PDF secara langsung.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. Atur DarkKhaki melalui [set_BackgroundColor()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundcolor/) menggunakan [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Tambahkan artefak ke halaman pertama dengan [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundColorToPdf(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundColor(Color::get_DarkKhaki());
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Panduan inspeksi dan penghapusan dipindahkan

<a id="remove-background-artifacts"></a>

Lihat [Remove Backgrounds](/pdf/id/cpp/remove-backgrounds/) untuk operasi ini.

## Topik artefak terkait

- [Remove Backgrounds](/pdf/id/cpp/remove-backgrounds/)
- [Work with PDF Artifacts](/pdf/id/cpp/artifacts/)
