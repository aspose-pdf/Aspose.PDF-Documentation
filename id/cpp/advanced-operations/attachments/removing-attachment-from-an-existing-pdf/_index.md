---
title: "Menghapus lampiran dari PDF dengan C++"
linktitle: "Menghapus lampiran dari PDF"
type: docs
weight: 30
url: /id/cpp/removing-attachment-from-an-existing-pdf/
description: "Hapus satu file tersemat berdasarkan kunci koleksinya atau hapus semua file tersemat dari sebuah PDF dengan Aspose.PDF for C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Menghapus satu atau semua file tersemat dari PDF dengan C++"
Abstract: "Gunakan DeleteByKey untuk menghapus entri tertentu dari koleksi file tersemat. Untuk mengosongkan koleksi, panggil Delete tanpa argumen, lalu simpan PDF."
---

Berikan jalur PDF asli sebagai `inputFile` dan jalur yang berbeda sebagai `outputFile` untuk mempertahankan PDF asli.

## Menghapus satu lampiran berdasarkan kunci

Gunakan kunci yang diberikan saat file ditambahkan. Kunci tersebut dapat berbeda dari nama file yang dikembalikan oleh [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. Buka `inputFile` dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) untuk mengakses [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) dokumen.
1. Berikan `rfc822.txt` ke [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) untuk menghapus entri dengan kunci tersebut.
1. Simpan PDF yang diperbarui ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## Menghapus semua file yang disematkan

1. Buka `inputFile` dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) untuk mengakses [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) dokumen.
1. Panggil [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) tanpa argumen untuk menghapus setiap entri dalam koleksi.
1. Simpan PDF yang diperbarui ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## Topik terkait lampiran

- [Mengelola lampiran PDF](/pdf/id/cpp/attachments/)
- [Menambahkan lampiran ke PDF](/pdf/id/cpp/add-attachment-to-pdf-document/)
- [Mengekstrak lampiran dari PDF](/pdf/id/cpp/extract-attachment/)
- [Membuat dan mengelola portofolio PDF](/pdf/id/cpp/portfolio/)
