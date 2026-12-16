---
title: "Membuat dan mengelola portofolio PDF dengan C++"
linktitle: "Membuat dan mengelola portofolio PDF"
type: docs
weight: 20
url: /id/cpp/portfolio/
description: "Buat portofolio PDF dari file Excel, Word, dan PNG atau hapus semua file dari portofolio yang ada dalam C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Mengelompokkan file dalam portofolio PDF dengan C++"
Abstract: "Buat sebuah koleksi dan tambahkan spesifikasi file dengan deskripsi untuk setiap file sumber. Pelajari cara menghapus semua file dari portofolio yang ada dan menyimpan hasilnya."
---

Portofolio PDF mengelompokkan file terkait dalam satu PDF sambil mempertahankan format aslinya. Gunakan [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) untuk membuat portofolio atau menghapus isinya.

## Membuat portofolio PDF

Tempatkan `sample_excel.xlsx`, `sample_word.docx`, dan `sample_image.png` di `inputDir` sebelum menjalankan contoh ini.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong.
1. Buat objek [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) dan tetapkan objek tersebut ke dokumen dengan [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. Untuk setiap nama file, gunakan [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) untuk menyusun jalur di `inputDir` dan buat [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dari jalur tersebut.
1. Atur deskripsi yang sesuai dengan [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. Ambil portofolio dengan [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) dan panggil [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) untuk menambahkan spesifikasi file.
1. Setelah menambahkan ketiga file, simpan portofolio ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## Menghapus semua file dari portofolio PDF

Gunakan portofolio yang dibuat pada contoh sebelumnya atau berikan portofolio PDF lain sebagai `inputFile`.

1. Buka portofolio dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) untuk mengambil [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) dari portofolio.
1. Panggil [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) tanpa argumen untuk menghapus semua file dari portofolio.
1. Simpan PDF yang diperbarui ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## Topik terkait lampiran

- [Mengelola lampiran PDF](/pdf/id/cpp/attachments/)
- [Menambahkan lampiran ke PDF](/pdf/id/cpp/add-attachment-to-pdf-document/)
- [Mengekstrak lampiran dari PDF](/pdf/id/cpp/extract-attachment/)
- [Menghapus lampiran dari PDF](/pdf/id/cpp/removing-attachment-from-an-existing-pdf/)
