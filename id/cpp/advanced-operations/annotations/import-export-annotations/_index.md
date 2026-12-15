---
title: Mengimpor dan mengekspor anotasi dalam C++
linktitle: Mengimpor dan MengeksporANNOTASI
type: docs
weight: 80
url: /id/cpp/import-export-annotations/
description: Menyalin anotasi dari halaman pertama PDF sumber ke dokumen PDF baru menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: mentransfer ANNOTASI PDF antar Dokumen dalam C++
Abstract: Pelajari cara menyalin anotasi dari halaman pertama PDF yang sudah ada ke dalam dokumen PDF baru menggunakan Aspose.PDF for C++. Contoh ini membuat halaman tujuan, menambahkan setiap anotasi sumber dengan AnnotationCollection::Add, lalu menyimpan hasilnya.
---

Aspose.PDF for C++ memungkinkan Anda mentransfer anotasi antardokumen PDF melalui koleksi Annotations pada halaman. Contoh berikut menyalin anotasi dari halaman pertama PDF yang ada ke halaman dalam dokumen baru.

## Menyalin anotasi dari satu PDF ke yang lain

Fungsi ImportExport menerima jalur PDF sumber dan jalur PDF output. Fungsi ini membuat halaman tujuan kosong dan menyalin anotasi sumber menggunakan Add(annot, true). Argumen true menunjukkan bahwa anotasi harus disalin, bukan dipindahkan.

Contoh ini hanya mentransfer anotasi. Teks, gambar, dan konten halaman lainnya dari halaman sumber tidak disalin. PDF masukan harus berisi setidaknya satu halaman.

1. Buka PDF sumber dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). tujuan.
1. Tambahkan [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) ke dokumen tujuan dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Dapatkan halaman sumber pertama melalui [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Iterasi melalui koleksi halaman sumber [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Salin setiap anotasi ke halaman tujuan dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/),, sertakan true sebagai argumen isCopy.
1. Simpan PDF tujuan dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
