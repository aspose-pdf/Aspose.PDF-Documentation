---
title: Menambahkan stempel teks ke PDF dalam C++
linktitle: Stempel Teks
type: docs
weight: 110
url: /id/cpp/text-stamps-in-the-pdf-file/
description: Menambahkan stempel teks ke halaman PDF dan mengonfigurasi font, warna, posisi, serta rotasinya menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menentukan Posisi, Memutar, dan Memberi Gaya pada Stempel Teks PDF dalam C++
Abstract: Pelajari cara menambahkan TextStamp ke halaman PDF menggunakan Aspose.PDF for C++. Konfigurasikan font, warna, posisi, mode latar belakang, dan rotasi stempel sebelum menyimpan.
---

Menambahkan stempel teks ke halaman PDF dan mengonfigurasi font, warna, posisi, serta rotasinya menggunakan Aspose.PDF for C++.

## Menambahkan stempel teks bergaya

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) yang berisi Stempel Contoh.
1. Atur mode latar belakang, posisi, dan rotasi 90 derajat.
1. Gunakan [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) untuk memilih Arial dan konfigurasikan keadaan teks stempel.
1. Panggil [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) pada halaman 1.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
