---
title: Memeriksa properti halaman PDF di C++
linktitle: Mendapatkan dan Mengatur Properti Halaman
type: docs
weight: 70
url: /id/cpp/get-and-set-page-properties/
description: Memeriksa jumlah halaman, kotak halaman, rotasi, dan jenis warna, serta menghitung jumlah halaman dokumen yang dihasilkan sebelum menyimpannya menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membaca Kotak Halaman, Rotasi, Jumlah Halaman, dan Warna PDF di C++
Abstract: Pelajari cara memeriksa kotak halaman, rotasi, jumlah halaman, dan jenis warna menggunakan Aspose.PDF for C++. Contoh-contoh tersebut juga menghitung jumlah halaman dokumen yang dihasilkan sebelum menyimpannya.
---

Memeriksa jumlah halaman, kotak halaman, rotasi, dan jenis warna, serta menghitung jumlah halaman dokumen yang dihasilkan sebelum menyimpannya dengan Aspose.PDF for C++.

## Periksa kotak halaman dan rotasi

Contoh ini menggunakan binding terstruktur C++17. Untuk perubahan pada properti halaman, lihat panduan ukuran halaman, pemotongan, dan rotasi di bagian ini.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). pertama.
1. Baca ArtBox, BleedBox, CropBox, MediaBox, TrimBox, dan Rect.
1. Cetak ukuran [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) dan koordinat masing-masing.
1. Cetak nomor halaman dan rotasi.

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## Membaca jumlah halaman

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Baca Jumlah dari [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Cetak jumlah halaman.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## Hitung jumlah halaman sebelum menyimpan

Ini membuat dokumen di memori dan tidak memerlukan PDF masukan atau menyimpan file keluaran.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan tambahkan satu halaman.
1. Tambahkan 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) paragraf.
1. Panggil [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) untuk meletakkan konten yang dihasilkan.
1. Baca dan cetak jumlah [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## Periksa jenis warna halaman

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui setiap [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Baca ColorType dan bandingkan dengan enumerasi [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/).
1. Cetak klasifikasi untuk setiap halaman.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
