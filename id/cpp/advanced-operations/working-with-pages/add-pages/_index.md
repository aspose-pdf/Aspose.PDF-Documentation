---
title: Tambahkan halaman PDF di C++
linktitle: Tambahkan Halaman
type: docs
weight: 10
url: /id/cpp/add-pages/
description: Tambahkan halaman kosong, sisipkan halaman di posisi tertentu, atau salin halaman dari PDF lain menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Sambungkan, Sisipkan, dan Salin Halaman ke dalam PDF di C++
Abstract: Pelajari cara menyambungkan halaman PDF kosong atau menyisipkannya pada posisi yang ditentukan menggunakan Aspose.PDF for C++. Contoh terpisah menunjukkan cara menyalin halaman dari dokumen PDF lain.
---

Tambahkan halaman kosong, sisipkan halaman di posisi tertentu, atau salin halaman dari PDF lain menggunakan Aspose.PDF for C++.

## Menambahkan halaman kosong di akhir

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) pada dokumen [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## Menyisipkan halaman kosong

Gunakan PDF masukan yang memiliki setidaknya satu halaman.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) pada [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) pada posisi 2.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## Menyalin satu halaman dari dokumen lain

Output berisi satu halaman teks baru diikuti oleh halaman yang disalin.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) keluaran dan buka PDF masukan.
1. Tambahkan halaman pertama dengan [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Panggil [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) untuk menambahkan halaman 1 dari PDF input.
1. Simpan hasilnya dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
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

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
