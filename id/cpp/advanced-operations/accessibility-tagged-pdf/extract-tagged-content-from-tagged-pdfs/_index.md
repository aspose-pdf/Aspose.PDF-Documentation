---
title: Memeriksa konten PDF bertag dalam C++
linktitle: Ekstraksi Konten Bertag
type: docs
weight: 20
url: /id/cpp/extract-tagged-content-from-tagged-pdfs/
description: Akses konten PDF bertag dalam C++, periksa akar struktur dan elemen anak, serta perbarui metadata aksesibilitas.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memeriksa Akar Struktur PDF dan Memperbarui Konten Bertag dalam C++
Abstract: Pelajari cara mengakses wadah konten bertag dan akar struktur logis menggunakan Aspose.PDF for C++. Periksa elemen-elemen anak dan perbarui konten serta metadata aksesibilitasnya.
---

Akses wadah konten bertag dan periksa struktur logis dokumen PDF menggunakan Aspose.PDF for C++. Contoh-contoh menunjukkan inisialisasi metadata, akses akar struktur, serta pemeriksaan dan modifikasi elemen-elemen anak.

## Mendapatkan wadah konten yang diberi tag

Akses konten yang diberi tag dan tetapkan metadata dokumen.

Contoh ini membuat dokumen baru; ia tidak mengekstrak teks dari PDF yang ada.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan dapatkan [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)-nya dengan [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Tetapkan judul dan bahasa dokumen dengan [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) dan [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Simpan dokumen dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetTaggedContent(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Simple Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");
    document->Save(outputFile);
}
```

## Mengakses akar struktur

Ambil akar pohon struktur dan elemen akar dokumen.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan dapatkan [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)-nya dengan [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Atur judul dokumen dan bahasa dengan [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) dan [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Dapatkan akar pohon struktur dengan [get_StructTreeRootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Dapatkan akar dokumen dengan [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cetak representasi string dari kedua akar.
1. Simpan dokumen dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetRootStructure(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    std::cout << "StructTreeRootElement: " << taggedContent->get_StructTreeRootElement()->ToString() << std::endl;
    std::cout << "RootElement: " << taggedContent->get_RootElement()->ToString() << std::endl;

    document->Save(outputFile);
}
```

## Periksa dan perbarui elemen anak

Baca properti aksesibilitas dari pohon struktur yang sudah ada dan perbarui elemen bersarang.

Contoh ini mengasumsikan bahwa akar berisi satu anak pada indeks 1. Periksa struktur masukan sebelum menerapkan pengindeksan yang sama ke dokumen lain.

1. Buka PDF tertag masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan dapatkan [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).-nya.
1. Baca anak-anak akar pohon struktur dengan [get_ChildElements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/).
1. Lakukan casting pada setiap anak yang relevan ke [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/) dan cetak judul, bahasa, teks sebenarnya, teks ekspansi, serta teks alternatifnya.
1. Pilih anak akar pada indeks 1 dan lakukan iterasi terhadap anak-anaknya.
1. Perbarui metadata untuk setiap anak yang relevan.
1. Simpan dokumen dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AccessChildElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto taggedContent = document->get_TaggedContent();

    auto elementList = taggedContent->get_StructTreeRootElement()->get_ChildElements();
    for (const auto& element : elementList) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            std::cout << "StructureElement properties - "
            << "title: " << structureElement->get_Title()
            << ", language: " << structureElement->get_Language()
            << ", actual_text: " << structureElement->get_ActualText()
            << ", expansion_text: " << structureElement->get_ExpansionText()
            << ", alternative_text: " << structureElement->get_AlternativeText() << std::endl;
        }
    }

    auto firstChild = taggedContent->get_RootElement()->get_ChildElements()->idx_get(1);
    for (const auto& element : firstChild->get_ChildElements()) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            structureElement->set_Title(u"title");
            structureElement->set_Language(u"fr-FR");
            structureElement->set_ActualText(u"actual text");
            structureElement->set_ExpansionText(u"exp");
            structureElement->set_AlternativeText(u"alt");
        }
    }

    document->Save(outputFile);
}
```
