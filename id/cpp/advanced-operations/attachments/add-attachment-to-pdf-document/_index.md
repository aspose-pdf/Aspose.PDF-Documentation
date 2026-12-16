---
title: "Menambahkan lampiran ke PDF dengan C++"
linktitle: "Menambahkan lampiran ke PDF"
type: docs
weight: 10
url: /id/cpp/add-attachment-to-pdf-document/
description: "Sematkan dokumen Word ke dalam PDF yang ada dengan Aspose.PDF for C++ dan gunakan nama file tersebut sebagai kunci koleksi."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Melampirkan dokumen Word ke PDF dengan C++"
Abstract: "Buat spesifikasi file dengan jalur dan deskripsi. Tambahkan ke koleksi file tersemat dan simpan PDF yang diperbarui."
---

Untuk melampirkan file pendukung ke PDF, tambahkan file tersebut ke koleksi file tersemat dalam dokumen. Tentukan jalur PDF asli di `inputFile` dan jalur PDF baru di `outputFile`.

Contoh berikut melampirkan `sample_word.docx` ke PDF yang sudah ada. Letakkan dokumen Word di direktori yang sama dengan PDF masukan.

1. Buka `inputFile` dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Gunakan [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) untuk menemukan direktori PDF masukan. Tambahkan `sample_word.docx` dengan [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/).
1. Buat [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dengan jalur dokumen Word dan deskripsi.
1. Ambil [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) dengan [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). Panggil [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) dengan nama yang dikembalikan oleh [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) sebagai kunci dan spesifikasi file sebagai nilai.
1. Simpan PDF yang diperbarui ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## Topik terkait lampiran

- [Mengelola lampiran PDF](/pdf/id/cpp/attachments/)
- [Mengekstrak lampiran dari PDF](/pdf/id/cpp/extract-attachment/)
- [Menghapus lampiran dari PDF](/pdf/id/cpp/removing-attachment-from-an-existing-pdf/)
- [Membuat dan mengelola portofolio PDF](/pdf/id/cpp/portfolio/)
