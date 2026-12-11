---
title: Menambahkan stempel gambar ke PDF dalam C++
linktitle: Stempel Gambar
type: docs
weight: 100
url: /id/cpp/image-stamps-in-pdf-page/
description: Menambahkan stempel gambar dengan pengaturan posisi, ukuran, rotasi, opasitas, atau kualitas, serta menambahkan gambar latar belakang kotak mengambang menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menentukan Posisi dan Gaya Stempel Gambar PDF dalam C++
Abstract: Pelajari cara mengonfigurasi posisi, dimensi, rotasi, opasitas, dan kualitas stempel gambar dengan Aspose.PDF for C++. Contoh-contoh juga menambahkan gambar latar belakang melalui kotak mengambang.
---

Menambahkan stempel gambar dengan pengaturan posisi, ukuran, rotasi, opasitas, atau kualitas, serta menambahkan gambar latar belakang kotak mengambang menggunakan Aspose.PDF for C++.

## Menambahkan stempel gambar yang diposisikan

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) dari imageFile.
1. Atur mode latar belakang, posisi, dimensi, rotasi, dan opacity.
1. Panggil [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) pada halaman 1.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Mengatur kualitas stempel gambar

Pengaturan kualitas rendah dapat memengaruhi tampilan gambar. Tinjau keluaran yang disimpan.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) dari imageFile.
1. Atur Kualitas menjadi 10.
1. Panggil [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) pada halaman 1.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Menambahkan gambar latar belakang kotak mengambang

Ini menambah kotak mengambang berbasis paragraf, bukan memanggil AddStamp().

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih halaman 1 dan buat [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) berukuran 200 x 100.
1. Konfigurasikan posisi, perataan, teks, dan batas.
1. Buatlah [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) dan tetapkan sebagai BackgroundImage.
1. Atur warna latar belakang dan tambahkan kotak tersebut ke paragraf halaman.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
