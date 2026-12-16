---
title: "Mengekstrak lampiran dari PDF dengan C++"
linktitle: "Mengekstrak lampiran dari PDF"
type: docs
weight: 50
url: /id/cpp/extract-attachment/
description: "Ekstrak file tersemat berdasarkan nama, periksa metadata file, dan simpan sebuah file dari anotasi lampiran PDF dalam C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Menyimpan lampiran PDF dan membaca metadata file dengan C++"
Abstract: "Cari file tertentu dalam koleksi file tersemat atau simpan semua file ke sebuah direktori. Contoh terpisah mengambil lampiran file pertama pada halaman 1."
---

Gunakan [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) untuk mengambil lampiran dokumen. Untuk file yang dilampirkan pada sebuah halaman, baca anotasi halaman tersebut.

Masukkan jalur PDF di `inputFile`. Untuk `outputFile`, pilih lokasi yang dapat ditulisi. Untuk `outputDir`, gunakan direktori yang sudah ada. Jika dua file memiliki nama yang sama, file kedua dapat menimpa file pertama.

## Mengekstrak lampiran berdasarkan nama

Contoh ini menyimpan lampiran pertama yang bernama `rfc822.txt` ke `outputFile`.

1. Buka `inputFile` dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Telusuri setiap spesifikasi file yang dikembalikan oleh [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. Bandingkan [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) dengan `rfc822.txt` untuk setiap entri.
1. Saat nama file cocok untuk pertama kalinya, buat `outputFile` dengan [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Gunakan [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) untuk menyalin isi aliran yang dikembalikan oleh [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) ke file tersebut.
1. Panggil [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) pada aliran keluaran, lalu keluar dari fungsi. Jika tidak ada nama yang cocok, lempar `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## Mengekstrak semua lampiran dan menampilkan metadatanya

Contoh berikut menyimpan setiap file tersemat ke `outputDir` dan mencetak metadatanya ke konsol.

1. Buka `inputFile` dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) dan proses setiap [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dalam koleksi.
1. Baca nama dengan [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). Jika kosong, coba [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). Jika keduanya kosong, buat nama seperti `attachment_1.bin`.
1. Cetak nama yang dipilih bersama deskripsi dari [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) dan tipe MIME dari [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. Jika [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) mengembalikan objek [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/), cetak tanggal pembuatan, tanggal modifikasi, dan ukuran dengan [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/), serta [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. Hapus komponen direktori dengan [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/). Ganti nama kosong, `.`, atau `..` dengan nama yang dihasilkan, kemudian gunakan [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) untuk menyusun jalur di `outputDir`.
1. Buat file keluaran dengan [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Gunakan [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) untuk menyalin isi aliran yang dikembalikan oleh [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) ke file tersebut, lalu panggil [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) pada aliran keluaran.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## Mengekstrak file dari anotasi lampiran file

Objek [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) mengaitkan file dengan lokasi pada halaman PDF. Untuk mengambil file, baca anotasi pada halaman tersebut.

Contoh ini hanya memeriksa halaman 1. Jika halaman berisi beberapa jenis anotasi, periksa jenis setiap anotasi sebelum memanggil `ExplicitCast`.

1. Buka `inputFile` dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Akses halaman dengan [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) dan pilih halaman 1 dengan [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Panggil [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan telusuri setiap anotasi dalam [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. Gunakan `ExplicitCast` untuk mengonversi anotasi ke tipe [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/). Jika hasilnya null, lanjutkan ke anotasi berikutnya.
1. Panggil [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) untuk mengambil [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). Ekstrak nama dasar dari [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) dengan [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/).
1. Awali nama dengan `extracted-` dan gunakan [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) untuk menyusun jalur di `outputDir`.
1. Buat file keluaran dengan [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Gunakan [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) untuk menyalin isi aliran yang dikembalikan oleh [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) ke file tersebut, lalu panggil [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) pada aliran keluaran.
1. Keluar dari fungsi setelah menyimpan file pertama. Jika loop berakhir tanpa menyimpan file, cetak pesan.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## Topik terkait lampiran

- [Mengelola lampiran PDF](/pdf/id/cpp/attachments/)
- [Menambahkan lampiran ke PDF](/pdf/id/cpp/add-attachment-to-pdf-document/)
- [Menghapus lampiran dari PDF](/pdf/id/cpp/removing-attachment-from-an-existing-pdf/)
- [Membuat dan mengelola portofolio PDF](/pdf/id/cpp/portfolio/)
