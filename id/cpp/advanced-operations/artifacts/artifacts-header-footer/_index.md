---
title: Menambahkan artefak header dan footer PDF di C++
linktitle: Menambahkan Header dan Footer
type: docs
weight: 70
url: /id/cpp/artifacts-header-footer/
description: Menambahkan artefak header dan footer bergaya ke halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menambahkan Teks Header dan Footer PDF yang DITENGAHKAN di C++
Abstract: Gunakan HeaderArtifact dan FooterArtifact untuk menambahkan teks tengah ke halaman 1. Kedua contoh tersebut menggunakan Arial 14-point dan teks berwarna navy.
---

Gunakan `HeaderArtifact` dan `FooterArtifact` untuk menambahkan teks berjalan sebagai artefak halaman. Setiap contoh hanya memodifikasi halaman pertama dan memerlukan ketersediaan Arial.

Input PDF harus berisi setidaknya satu halaman. Konfigurasikan Aspose.PDF for C++ dan gunakan jalur keluaran yang dapat ditulis untuk contoh-contoh yang menyimpan PDF.

## Menambahkan artefak header

Tambahkan teks tengah 'Sample Header' ke halaman pertama.

1. Buka PDF input menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) dan atur teksnya.
1. Konfigurasikan [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)-nya dengan Arial, ukuran 14, dan teks navy.
1. Setel perataan horizontal [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) ke Tengah.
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

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Menambahkan artefak footer

Tambahkan teks tengah Sample Footer ke halaman pertama.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) dan atur teksnya.
1. Konfigurasikan [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)-nya dengan Arial, ukuran 14, dan teks berwarna navy.
1. Atur perataan horizontal [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) menjadi Tengah.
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

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Panduan inspeksi dan pengangkatan telah dipindahkan

<a id="delete-header-and-footer-artifacts"></a>

Lihat [Hapus Header dan Footer](/pdf/id/cpp/remove-headers-footers/) untuk operasi ini.

## Topik-artefak terkait

- [Hapus Header dan Footer](/pdf/id/cpp/remove-headers-footers/)
- [Bekerja dengan PDF Artefak](/pdf/id/cpp/artifacts/)
