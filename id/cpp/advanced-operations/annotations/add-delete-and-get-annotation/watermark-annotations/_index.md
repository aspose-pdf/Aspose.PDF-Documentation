---
title: Anotasi Watermark di C++
linktitle: Anotasi Watermark
type: docs
weight: 70
url: /id/cpp/watermark-annotations/
description: Menambahkan anotasi watermark teks, memeriksa persegi panjangnya, dan menghapus anotasi watermark dari halaman PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membuat dan Mengelola Anotasi Watermark Teks di C++
Abstract: Menambahkan anotasi watermark teks multiline dengan Aspose.PDF for C++ serta mengonfigurasi font, ukuran, warna, dan tingkat opasitasnya. Contoh-contoh tersebut juga membaca persegi panjang anotasi watermark dan menghapus anotasi watermark dari halaman pertama.
---

Membuat anotasi watermark yang berisi tiga baris teks, memeriksa persegi panjang watermark, atau menghapus anotasi watermark dari halaman pertama. Contoh pembuatan menggunakan Arial dengan ukuran 25 poin, teks berwarna biru, dan tingkat opasitas 0,5.

Snippet-snippet ini mempertahankan namespace contoh dan menyertakan file-file include. Asumsinya adalah SDK Aspose.PDF for C++ telah dikonfigurasi. Fungsi-fungsi yang membuka PDF yang sudah ada umumnya menggunakan halaman pertamanya; sediakan PDF yang berisi teks, anotasi, atau sumber daya media yang diharapkan. Koordinat diambil dari fixture yang diberikan dan sebaiknya disesuaikan untuk dokumen lainnya.

## Menambahkan anotasi stempel (watermark)

Tempatkan stempel tiga baris berwarna biru pada halaman 1 menggunakan font Arial berukuran 25 poin dengan opasitas 0,5.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [WatermarkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/) dengan persegi panjang target.
1. Tambahkan dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Konfigurasikan [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) dengan font, ukuran, dan warna.
1. Atur opacity dan berikan [SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/settextandstate/). pada baris teks.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WatermarkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto watermarkAnnotation = MakeObject<WatermarkAnnotation>(
            page,
            MakeObject<Rectangle>(100, 100, 400, 200, true));

    page->get_Annotations()->Add(watermarkAnnotation);

    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Color::get_Blue());
    textState->set_FontSize(25);
    textState->set_Font(FontRepository::FindFont(u"Arial"));

    watermarkAnnotation->set_Opacity(0.5);
    watermarkAnnotation->SetTextAndState(MakeArray<String>({u"HELLO", u"Line 1", u"Line 2"}), textState);

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```

## Mendapatkan anotasi tanda air

Temukan anotasi tanda air pada halaman pertama dan cetak persegi batasnya.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui kumpulan [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) pada halaman pertama.
1. Filter anotasi menggunakan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Baca persegi panjang [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) yang cocok dan cetak hasilnya.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            std::cout << a->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Watermark
```

## Menghapus anotasi tanda air

Kumpulkan anotasi tanda air pada halaman pertama, lalu hapus objek yang telah dikumpulkan. Kumpulan tersebut tidak dimodifikasi selama enumerasi.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan saring berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang cocok sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang dikumpulkan menggunakan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            toDelete.push_back(a);
        }
    }
    for (auto a : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(a);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```
