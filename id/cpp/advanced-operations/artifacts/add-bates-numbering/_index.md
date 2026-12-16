---
title: Menambahkan penomoran Bates ke PDF dalam C++
linktitle: Menambahkan Penomoran Bates
type: docs
weight: 10
url: /id/cpp/add-bates-numbering/
description: Menerapkan penomoran Bates enam digit melalui API langsung atau melalui paginasi menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menerapkan Identifikasi Bates Berurutan ke Halaman PDF dalam C++
Abstract: Konfigurasikan sebuah BatesNArtifact bersama dan terapkan menggunakan AddBatesNumbering atau AddPagination. Kedua contoh C++ yang diberikan menambahkan dua halaman kosong sebelum menomori semua halaman dokumen.
---

Penomoran Bates memberikan identifier berurutan pada halaman. Kedua contoh penambahan C++ di atas menambahkan dua halaman kosong ke dokumen input sebelum menomori seluruh kumpulan halaman. Perilaku ini berbeda dari contoh-contoh Python, yang hanya menomori halaman-halaman yang sudah ada.

Pembantu bersama menetapkan enam digit yang dimulai dari `000001`, tanpa awalan atau akhiran, dan posisi di pojok kanan bawah. Simpan sebagai `bates-artifact.h` di samping contoh penjumlahan mana pun. Konfigurasikan SDK dan pilih jalur keluaran yang dapat ditulis.

## Mengonfigurasi artefak Bates bersama

Simpan pembantu berikut sebagai bates-artifact.h di samping contoh penjumlahan. Pembantu ini mengonfigurasikan enam digit yang dimulai dari 1, untuk semua halaman hingga akhir dokumen, tanpa awalan atau akhiran, perataan di pojok kanan bawah, serta margin eksplisit.

1. Buat [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Tetapkan jangkauan halaman dan subbagiannya menggunakan properti [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Tetapkan jumlah digit, nomor awal, awalan, dan akhiran pada [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Konfigurasikan perataan dan margin melalui properti [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## Menambahkan penomoran Bates secara langsung

Lampirkan dua halaman kosong dan terapkan artefak Bates bersama ke halaman dokumen.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lampirkan dua halaman dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Panggil CreateBatesArtifact() untuk memperoleh [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/). yang dikonfigurasi.
1. Terapkan dengan [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## Menambahkan penomoran Bates melalui paginasi

Gunakan helper yang sama, tetapi lewati artefak Bates dalam bentuk kumpulan objek PaginationArtifact ke AddPagination().

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan dua halaman dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Panggil CreateBatesArtifact() dan tambahkan hasilnya ke dalam daftar objek [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Panggil [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) untuk koleksi halaman dokumen.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## Panduan inspeksi dan penghapusan telah dipindahkan

<a id="delete-bates-numbering"></a>

Lihat [Hapus Penomoran Bates](/pdf/id/cpp/remove-bates-numbering/) untuk operasi ini.

## Topik terkait artefak

- [Hapus Penomoran Bates](/pdf/id/cpp/remove-bates-numbering/)
- [Bekerja dengan Artifact PDF](/pdf/id/cpp/artifacts/)
