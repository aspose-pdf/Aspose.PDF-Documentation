---
title: Memisah file PDF di C++
linktitle: Memisah file PDF
type: docs
weight: 60
url: /id/cpp/split-pdf/
description: Memisah PDF menjadi file-file terpisah satu halaman di C++ menggunakan Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengekspor Setiap Halaman PDF ke File Terpisah di C++
Abstract: Pelajari cara memisah PDF menjadi dokumen-dokumen halaman tunggal individual menggunakan Aspose.PDF for C++. Salin setiap halaman sumber ke dalam dokumen baru dan simpan dengan nama file unik, sambil melaporkan kesalahan halaman dan tetap melanjutkan pemrosesan.
---

Mengekspor setiap halaman dari PDF ke file masing-masing untuk ditinjau atau diproses lebih lanjut.

## Memisahkan PDF menjadi file berisi satu halaman

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Melakukan iterasi terhadap [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), mulai dari indeks 1.
1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) kosong untuk setiap halaman.
1. Salin halaman sumber ke dalam dokumen baru menggunakan [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Simpan setiap dokumen dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) menggunakan nama unik seperti page_1.pdf.
1. Laporkan kesalahan pemrosesan halaman apa pun dan lanjutkan dengan halaman-halaman lainnya.

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
