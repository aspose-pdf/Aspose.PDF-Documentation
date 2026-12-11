---
title: Lisensi dan evaluasi
linktitle: Lisensi dan batasan
type: docs
weight: 50
url: /id/cpp/licensing/
description: Evaluasi Aspose.PDF for C++, pahami batasan evaluasi, dan terapkan lisensi dari file atau stream.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Terapkan Lisensi ke Aspose.PDF for C++
Abstract: Evaluasi pustaka dengan batasan uji coba yang didokumentasikan atau terapkan lisensi sebelum memproses dokumen. Contoh-contoh menunjukkan cara memuat lisensi dari path file eksplisit atau stream yang dapat dibaca.
---

Aspose.PDF for C++ dapat dievaluasi sebelum pembelian. Dokumentasi evaluasi menjelaskan output yang diberi tanda air dan batasan empat item yang diproses per koleksi.

Minta [lisensi sementara](https://purchase.aspose.com/temporary-license/) jika Anda perlu mengevaluasi tanpa batasan-batasan ini. Lihat [pilihan harga dan pembelian](https://purchase.aspose.com/pricing/pdf/cpp/) untuk lisensi komersial.

## Menerapkan lisensi dari file

1. Buat objek [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/).
1. Panggil [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) dengan jalur lisensi sebelum memproses PDF.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## Menerapkan lisensi dari aliran data

Buka file lisensi sebagai aliran yang dapat dibaca, lalu berikan ke SetLicense().

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

Gunakan path eksplisit untuk menghindari ketergantungan pada pencarian direktori kerja. Gunakan inisialisasi yang sama untuk lisensi yang dibeli atau sementara.
