---
title: Ekstraksi teks dasar dalam C++
linktitle: Ekstraksi Teks Dasar
type: docs
weight: 10
url: /id/cpp/basic-text-extraction/
description: Ekstraksi teks dari semua halaman, halaman pertama, atau paragraf yang terdeteksi menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekstraksi Teks Dokumen PDF, Halaman, dan Paragraf dalam C++
Abstract: Pelajari cara mengekstraksi teks dari semua halaman PDF atau halaman terpilih menggunakan TextAbsorber dalam Aspose.PDF for C++. Gunakan ParagraphAbsorber untuk memeriksa paragraf yang terdeteksi dan mengumpulkan teksnya.
---

Ekstraksi teks dari semua halaman, halaman pertama, atau paragraf yang terdeteksi menggunakan Aspose.PDF for C++.

## Mengekstrak teks dari semua halaman

Kumpulkan teks dokumen ke dalam satu file output.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Pasang absorber ke metode Accept() dari koleksi halaman.
1. Baca properti Text dari absorber.
1. Tuliskan teks yang diekstraksi ke file keluaran.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
