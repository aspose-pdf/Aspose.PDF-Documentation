---
title: Bekerja dengan grafik vektor di C++
linktitle: Bekerja dengan Grafik Vektor
type: docs
weight: 110
url: /id/cpp/working-with-vector-graphics/
description: Periksa, pindahkan, hapus, dan salin grafik vektor antar halaman PDF menggunakan GraphicsAbsorber dengan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Periksa dan Modifikasi Elemen Vektor PDF dengan GraphicsAbsorber di C++
Abstract: Gunakan GraphicsAbsorber di Aspose.PDF for C++ untuk memeriksa elemen vektor dan operator-operatornya pada halaman PDF. Contoh-contoh tersebut memindahkan elemen, menghapusnya menggunakan filter posisi, dan menyalin grafik ke halaman baru dengan metode berbasis individu atau koleksi.
---

Aspose.PDF for C++ menyediakan kelas [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) untuk memeriksa dan memodifikasi grafik vektor dalam PDF yang sudah ada. Kunjungi sebuah halaman untuk memperoleh elemen grafiknya, lalu periksa propertinya, ubah posisinya, hapus, atau salin ke halaman lainnya.

Contoh-contoh di bawah ini beroperasi pada halaman pertama, sehingga PDF masukan harus berisi setidaknya satu halaman. Setiap fungsi menerima jalur PDF masukan; contoh yang memodifikasi dokumen juga menerima jalur PDF keluaran. Konfigurasikan Aspose.PDF for C++ sebelum menggunakan potongan kode tersebut.

## Periksa grafik vektor

GraphicsAbsorber membaca elemen grafis dari halaman yang dipilih. Contoh ini mencetak nomor halaman sumber, posisi, dan jumlah operator untuk setiap elemen. Contoh ini tidak menyimpan PDF yang telah dimodifikasi atau mengekspor grafis ke file terpisah.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). input PDF.
1. Buat [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) dan panggil [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) di halaman pertama.
1. Iterate through [GraphicsAbsorber::get_Elements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/get_elements/).
1. Baca halaman sumber [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/), posisi, dan operator, lalu cetak nilai-nilainya.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void UsingGraphicsAbsorber(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    for (auto element : graphicsAbsorber->get_Elements())
    {
        std::cout << "Page Number: " << element->get_SourcePage()->get_Number() << std::endl;
        std::cout << "Position: (" << element->get_Position()->get_X() << ", "
                  << element->get_Position()->get_Y() << ")" << std::endl;
        std::cout << "Number of Operators: " << element->get_Operators()->get_Count() << std::endl;
    }
}
```

## Geser grafik vektor

Pindahkan setiap elemen grafik yang diekstrak pada halaman pertama dengan menambahkan 150 ke posisi X-nya dan mengurangi 10 dari posisi Y-nya. Contoh ini mengelompokkan perubahan melalui absorber sebelum menyimpan.

1. Buka PDF input dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat sebuah [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) dan panggil [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) pada halaman pertama.
1. Panggil [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) sebelum mengubah elemen.
1. Baca setiap [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) posisi.
1. Atur posisinya baru dengan [set_Position()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/set_position/) dan sebuah [Point](https://reference.aspose.com/pdf/cpp/aspose.pdf/point/) yang berisi koordinat yang telah digeser.
1. Panggil [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/) untuk menerapkan pembaruan yang tertunda.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void MoveGraphics(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        auto position = element->get_Position();
        element->set_Position(MakeObject<Point>(position->get_X() + 150, position->get_Y() - 10));
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

## Menghapus grafik vektor

### Menghapus elemen individu

Tentukan persegi panjang (70, 248, 170, 252) dan hapus elemen-elemen yang Posisinya memenuhi Rectangle::Contains(position, false). Ini adalah filter berbasis posisi; bukan pengujian terhadap apakah seluruh grafik berada di dalam atau berpotongan dengan persegi panjang tersebut.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) dan panggil [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) pada halaman pertama.
1. Buat [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Panggil [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) sebelum mengubah elemen.
1. Periksa posisi setiap elemen dengan [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/).
1. Panggil [GraphicElement::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/remove/) pada elemen yang cocok.
1. Panggil [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/) untuk menerapkan pembaruan yang tertunda.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            element->Remove();
        }
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

### Menghapus sekumpulan elemen

Gunakan filter posisi yang sama untuk mengumpulkan elemen yang cocok terlebih dahulu, lalu kirimkan koleksi tersebut ke Page::DeleteGraphics(). Versi ini mengelompokkan pembaruan melalui koleksi Contents halaman.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF masukan.
1. Buat [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) dan panggil [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) pada halaman pertama.
1. Buat [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) dan [GraphicElementCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelementcollection/). kosong.
1. Gunakan [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/) untuk menguji posisi setiap elemen dan menambahkan elemen yang cocok ke dalam koleksi.
1. Panggil [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) pada koleksi Halaman Isi.
1. Hapus elemen-elemen yang telah dikumpulkan dengan [Page::DeleteGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/deletegraphics/).
1. Panggil [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) pada koleksi Konten halaman.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    auto removedElements = MakeObject<GraphicElementCollection>();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            removedElements->Add(element);
        }
    }
    page->get_Contents()->SuppressUpdate();
    page->DeleteGraphics(removedElements);
    page->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

## Menyalin grafik vektor ke halaman lain

### Menambahkan elemen satu per satu

Tambahkan halaman baru ke dokumen yang sama dan salin setiap elemen grafis dari halaman pertama menggunakan AddOnPage(). Halaman baru tidak selalu merupakan halaman ke-2 ketika input sudah berisi beberapa halaman. Contoh ini menyalin grafik yang diekstraksi, bukan seluruh halaman sumber.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan halaman pertama dan tambahkan halaman tujuan dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) dan panggil [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) pada halaman pertama.
1. Panggil [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) pada koleksi Konten halaman tujuan.
1. Iterasi melalui elemen yang diekstrak dan panggil [GraphicElement::AddOnPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/addonpage/) untuk halaman tujuan.
1. Panggil [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) pada koleksi Konten halaman tujuan.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        element->AddOnPage(page2);
    }
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

### Menambahkan kumpulan elemen

Tambahkan halaman baru dan teruskan koleksi elemen grafis yang diekstrak ke AddGraphics(). Ini menyediakan alternatif berbasis koleksi daripada memanggil AddOnPage() untuk setiap elemen.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF input.
1. Lampirkan halaman tujuan dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) dan panggil [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) pada halaman pertama.
1. Panggil [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) pada koleksi Konten halaman tujuan.
1. Salin koleksi yang diekstrak dengan [Page::AddGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addgraphics/).
1. Panggil [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) pada koleksi Konten halaman tujuan.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    page2->AddGraphics(graphicsAbsorber->get_Elements());
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```
