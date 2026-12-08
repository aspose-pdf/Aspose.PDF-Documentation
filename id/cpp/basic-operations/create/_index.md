---
title: Membuat dokumen PDF secara programatik
linktitle: Membuat PDF
type: docs
weight: 10
url: /id/cpp/create-document/
description: Membuat dokumen PDF dalam C++, menambahkan halaman dan teks, lalu menyimpannya menggunakan Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menghasilkan Halaman PDF dengan Teks dalam C++
Abstract: Pelajari cara membuat dokumen PDF, menambahkan halaman, dan menyisipkan TextFragment dengan Aspose.PDF for C++. Contoh ini menyimpan dokumen satu halaman yang berisi teks Hello World!.
---

Membuat file PDF secara programatik untuk laporan, faktur, dan dokumen lain yang dihasilkan.

## Buatlah PDF berisi teks

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). kosong.
1. Tambahkan halaman ke dokumen dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) yang berisi Hello World!.
1. Tambahkan fragmen teks ke koleksi [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) halaman tersebut.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
