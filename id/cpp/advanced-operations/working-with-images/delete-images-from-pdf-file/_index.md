---
title: Hapus gambar dari PDF dalam C++
linktitle: Hapus Gambar
type: docs
weight: 20
url: /id/cpp/delete-images-from-pdf-file/
description: Hapus sumber daya gambar pertama dari halaman PDF pertama menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Sumber Daya Gambar Tertanam dari PDF dalam C++
Abstract: Pelajari cara menghapus sumber daya gambar dari halaman PDF menggunakan Aspose.PDF for C++. Contoh ini menghapus gambar pertama dari halaman pertama dan menyimpan dokumen yang telah dimodifikasi.
---

Hapus sumber daya gambar pertama dari halaman PDF pertama menggunakan Aspose.PDF for C++.

## Menghapus sumber daya gambar pertama

PDF harus berisi halaman 1 dan setidaknya satu sumber daya gambar di halaman tersebut. Contoh ini tidak melakukan iterasi melalui setiap halaman atau gambar.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih halaman 1 dan ambil [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).-nya.
1. Panggil [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) pada koleksi gambar.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
