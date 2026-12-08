---
title: Buka dokumen PDF secara programatik
linktitle: Buka PDF
type: docs
weight: 20
url: /id/cpp/open-pdf-document/
description: Buka file PDF di C++ dari jalur, stream, atau memori dan muat dokumen yang dilindungi kata sandi.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Muat File PDF dari Jalur, Stream, dan Memori di C++
Abstract: Pelajari cara membuka dokumen PDF dari jalur file, stream file, atau memori menggunakan Aspose.PDF for C++. Contoh-contoh juga memuat file yang dilindungi kata sandi dan membaca jumlah halaman dokumen.
---

## Membuka PDF dari sebuah file

1. Tetapkan jalur file input ke [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Baca jumlah halaman menggunakan [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Cetak jumlah halaman.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocument(String path_infile)
{
    auto document = MakeObject<Document>(path_infile);
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## Membuka PDF dari aliran file

1. Buka aliran yang dapat dibaca menggunakan [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/).
1. Tetapkan aliran ke [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Baca jumlah halaman dengan [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Cetak jumlah halaman.

```cpp
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

//Open existing PDF document from stream
void OpenDocumentStream(String path_infile)
{
    auto document = MakeObject<Document>(System::IO::File::OpenRead(path_infile));
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## Membuka PDF dari memori

1. Baca input PDF ke dalam array byte.
1. Buat [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) dari array byte.
1. Kirimkan stream memori ke [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Baca jumlah halaman dengan [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Cetak jumlah halaman.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocumentMemory(String path_infile)
{
    auto bytes = System::IO::File::ReadAllBytes(path_infile);
    auto document = MakeObject<Document>(MakeObject<System::IO::MemoryStream>(bytes));

    int countPages = document->get_Pages()->get_Count();
    std::cout << "Pages " << countPages << std::endl;
}
```

## Membuka PDF yang dilindungi kata sandi

1. Teruskan jalur file masukan dan kata sandi ke [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Baca jumlah halaman dengan [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Cetak jumlah halaman.
1. Menangkap [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) jika kata sandi salah.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

// Open encrypted PDF document
void OpenDocumentWithPassword(String path_infile)
{
	const String OWNER_PASSWORD (u"ownerpassword");

    auto document = MakeObject<Document>(path_infile, OWNER_PASSWORD);
    int countPages = document->get_Pages()->get_Count();

    std::cout << "Pages " << countPages << std::endl;

}
```
