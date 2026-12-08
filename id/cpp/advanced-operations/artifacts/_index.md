---
title: Bekerja dengan artefak PDF dalam C++
linktitle: Bekerja dengan Artefak
type: docs
weight: 170
url: /id/cpp/artifacts/
description: Menambahkan, memeriksa, dan menghapus artefak PDF dalam C++, termasuk latar belakang, tanda air, kepala halaman, kaki halaman, dan penomoran Bates.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengelola Artefak Halaman PDF dalam C++
Abstract: Pilih panduan tugas untuk menambahkan dan menghapus artefak PDF, membaca detail tanda air, serta menghitung subjenis artefak penomoran. Contoh-contoh menggunakan API artefak C++ asli.
---

Artefak PDF mewakili elemen halaman seperti latar belakang hiasan, kepala dan kaki halaman berjalan, serta tanda air. Dalam PDF yang ditandai, artefak membedakan elemen-elemen ini dari konten dokumen yang bermakna.

## Pilih panduan

### Menambahkan artefak

- [Tambahkan Latar Belakang](/pdf/id/cpp/add-backgrounds/)
- [Tambahkan Tanda Air](/pdf/id/cpp/add-watermarks/)
- [Tambahkan Penomoran Bates](/pdf/id/cpp/add-bates-numbering/)
- [Tambahkan Kop dan Footer](/pdf/id/cpp/artifacts-header-footer/)

### Periksa artifak

- [Hitung Artifak Pagination berdasarkan Subtipe](/pdf/id/cpp/counting-artifacts/)
- [Ekstrak Detail Tanda Air](/pdf/id/cpp/extract-watermarks/)

### Menghapus artifak

- [Hapus Latar Belakang](/pdf/id/cpp/remove-backgrounds/)
- [Hapus Tanda Air](/pdf/id/cpp/remove-watermarks/)
- [Hapus Penomoran Bates](/pdf/id/cpp/remove-bates-numbering/)
- [Hapus Header dan Footer](/pdf/id/cpp/remove-headers-footers/)

## Bekerja dengan Artifact API

Gunakan [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) untuk mengakses [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/). Kelas dasar [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) menyediakan properti umum untuk [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/), dan [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Tugas | Properti dan metode API |
| --- | --- |
| Mengklasifikasikan artefak | Periksa `get_Type()` dan `get_Subtype()`. |
| Baca detail tanda air | Gunakan `get_Text()` dan `get_Rectangle()`. |
| Konfigurasikan teks | Gunakan `get_TextState()` atau `SetTextAndState()`. |
| Konfigurasi penempatan | Atur perataan dan margin artefak. |
| Konfigurasi tampilan | Atur rotasi dan transparansi; gunakan `set_IsBackground(true)` untuk penempatan di belakang konten halaman. |
| Tambah atau hapus artefak | Panggil `ArtifactCollection::Add()` atau `Delete()`. |

Sebagian besar contoh memproses halaman pertama. Penomoran Bates menggunakan kumpulan halaman dokumen; kedua contoh penambahan C++ juga menambahkan dua halaman kosong. Panduan penghapusan menyatakan klasifikasi artefak yang dihapusnya.
