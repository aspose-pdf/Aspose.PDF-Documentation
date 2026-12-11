---
title: Bekerja dengan metadata file PDF dalam C++
linktitle: Metadata File PDF
type: docs
weight: 200
url: /id/cpp/pdf-file-metadata/
description: Membaca dan memperbarui informasi dokumen PDF, mendaftarkan awalan namespace XMP, serta menetapkan nilai XMP menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mendapatkan dan Menetapkan Properti Dokumen PDF serta Metadata XMP dalam C++
Abstract: Pelajari cara membaca dan memperbarui field informasi PDF seperti penulis, judul, kata kunci, tanggal, dan lainnya menggunakan Aspose.PDF for C++. Contoh-contoh tersebut juga mendaftarkan awalan namespace XMP serta menambahkan nilai timestamp dan string melalui XmpValue.
---

Halaman ini mencakup empat contoh yang disediakan untuk membaca informasi file, mendaftarkan awalan namespace XMP, memperbarui properti standar, serta menambahkan nilai XMP.

Gunakan [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) untuk bidang-bidang seperti author (penulis), title (judul), subject (subyek), keywords (kata kunci), dan dates (tanggal). Gunakan [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) untuk properti XMP dan bungkus nilai C++ dalam [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

Konfigurasikan proyek Anda untuk menyertakan dan mengaitkan Aspose.PDF bagi C++, sediakan PDF masukan, dan buat direktori keluaran sebelum memanggil contoh-contoh. cuplikan kode menghilangkan include pdf-file-metadata.h yang spesifik proyek. Fungsi pembacaan mencetak informasi tanpa menyimpan file; setiap fungsi penulisan menerima path keluaran sendiri.

## Mendapatkan informasi file PDF

Baca informasi dokumen standar dan cetak nilainya tanpa memodifikasi PDF.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Akses [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)-nya melalui get_Info().
1. Baca Author, CreationDate, Keywords, ModDate, Subject, dan Title.
1. Cetak nilai-nilai ke konsol.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## Mengatur metadata XMP dengan awalan namespace

Daftarkan awalan xmp untuk namespace Adobe XMP dan tambahkan stempel waktu modifikasi.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Akses [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) dan panggil [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) dengan awalan xmp dan URI namespace.
1. Dapatkan [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) saat ini dan format dengan format putaran-balik o.
1. Bungkus cap waktu yang telah diformat dalam [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) dan panggil [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) untuk xmp:ModifyDate.
1. Simpan PDF yang telah diperbarui dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## Tetapkan informasi file PDF

Perbarui field informasi dokumen dan simpan PDF keluaran terpisah.

Contoh ini menetapkan waktu saat ini ke baik CreationDate maupun ModDate, menggantikan tanggal pembuatan yang ada sebelumnya. Sesuaikan penugasan tersebut jika Anda ingin mempertahankan tanggal asli.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan akses [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).-nya.
1. Dapatkan waktu saat ini dengan [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. Tetapkan Author, CreationDate, Keywords, ModDate, Subject, dan Title.
1. Tetapkan Producer dan Creator.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) dan cetak jalur keluaran.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## Tetapkan nilai properti XMP

Tambahkan tanggal pembuatan contoh, nama panggilan, dan properti khusus ke metadata PDF.

Contoh ini mempertahankan nama xmp:CustomProperty yang diberikan. Anggap sebagai data aplikasi contoh, bukan sebagai properti XMP standar.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Akses [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) melalui get_Metadata().
1. Bungkus string putaran-saat-ini [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) dalam [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) dan tambahkan xmp:CreateDate.
1. Tambahkan xmp:Nickname dan xmp:CustomProperty menggunakan string [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).
1. Simpan PDF yang telah diperbarui dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) dan cetak jalur keluaran.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
