---
title: Periksa font dalam PDF di C++
linktitle: Ekstrak Font dari PDF
type: docs
weight: 30
url: /id/cpp/extract-fonts-from-pdf/
description: Daftarkan nama-nama font yang digunakan dalam dokumen PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Daftarkan Nama-Nama Font yang Digunakan dalam Dokumen PDF di C++
Abstract: Pelajari cara mengambil koleksi font dari dokumen PDF menggunakan Aspose.PDF for C++. Gunakan GetAllFonts() dan FontName untuk mendaftarkan nama-nama font tanpa mengekspor file font yang disematkan.
---

Daftarkan nama-nama font yang digunakan dalam dokumen PDF menggunakan Aspose.PDF for C++.

## Daftar nama font dokumen

Periksa kumpulan font dokumen dan cetak setiap namanya.

Contoh ini mencantumkan nama-nama font; tidak menyimpan file font yang ditanamkan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil GetAllFonts() melalui utilitas font dokumen.
1. Iterasi melalui objek [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) dan baca FontName.
1. Cetak setiap nama font.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
