---
title: Anotasi teks dalam C++
linktitle: Anotasi teks
type: docs
weight: 10
url: /id/cpp/text-based-annotations/
description: Buat, periksa, dan hapus anotasi teks bebas, penyorotan, garis Coret, garis Coret bergelombang, dan garis bawah pada file PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat dan Ekstrak Tanda Markup Teks PDF dalam C++
Abstract: Buat, periksa, dan hapus anotasi teks bebas, penyorotan, garis Coret, garis Coret bergelombang, dan garis bawah dengan Aspose.PDF for C++. Contoh tambahan mencakup mengatur titik kuadran garis bawah, mengekstrak teks dan fragmen yang ditandai, menyaring garis bawah berdasarkan judul, serta meratakan garis bawah menjadi konten halaman.
---

Contoh-contoh mencakup teks bebas dan penandaan teks pada halaman pertama PDF, termasuk kuadrilateral garis bawah, ekstraksi teks yang ditandai, penyaringan berdasarkan judul penulis, dan pelurusan (flattening).

Potongan kode tersebut mempertahankan ruang nama contoh dan menyertakan file-file include. Mereka mengasumsikan Aspose.PDF for C++ telah dikonfigurasi. Fungsi-fungsi yang membuka PDF yang sudah ada umumnya menggunakan halaman pertamanya; berikan PDF yang berisi teks, anotasi, atau sumber daya media yang diharapkan. Koordinat diambil dari fixture yang diberikan dan sebaiknya disesuaikan untuk dokumen lainnya.

## Menambahkan anotasi teks bebas

Buat anotasi teks bebas pada halaman 1, konfigurasikan judul dan warnanya, lalu simpan PDF yang telah diperbarui. Contoh ini mengonfigurasi tampilan dan judul anotasi, tetapi tidak mengatur isi (Contents).

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pertama dan buat [FreeTextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/freetextannotation/) dengan koordinat yang diberikan.
1. Konfigurasikan properti anotasi yang ditampilkan dalam contoh.
1. Tambahkan melalui [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FreeTextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void FreeTextAnnotationAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto freeTextAnnotation = MakeObject<FreeTextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299, 713, 308, 720, true),
            MakeObject<DefaultAppearance>());
        freeTextAnnotation->set_Title(u"Aspose User");
        freeTextAnnotation->set_Color(Color::get_LightGreen());

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(freeTextAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan anotasi teks bebas

Temukan anotasi teks bebas di halaman pertama dan cetak persegi panjang pembatasnya.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filter the annotations using [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Baca persegi panjang yang cocok [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) dan cetak mereka.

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

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Menghapus anotasi teks bebas

Kumpulkan anotasi teks bebas di halaman pertama, lalu hapus objek-objek yang telah dikumpulkan. Koleksi tidak dimodifikasi selama enumerasi.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan filter berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang sesuai sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang dikumpulkan dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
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

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Menambahkan anotasi penyorotan

Buat anotasi sorotan pada halaman 1, dan simpan PDF yang telah diperbarui.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). dengan PDF input.
1. Dapatkan [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pertama dan buat [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) dengan koordinat yang diberikan.
1. Konfigurasikan properti anotasi yang ditampilkan dalam contoh.
1. Tambahkan melalui [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto highlightAnnotation = MakeObject<HighlightAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(300, 750, 320, 770, true));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(highlightAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan anotasi sorotan

Cari anotasi sorot pada halaman pertama dan cetak persegi empat batasnya.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). dengan input PDF.
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Saring anotasi menggunakan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Baca persegi panjang [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) yang cocok dan cetak.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Menghapus anotasi sorot

Kumpulkan anotasi sorot pada halaman pertama, lalu hapus objek yang telah dikumpulkan. Koleksi tidak dimodifikasi selama enumerasi.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF masukan.
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan saring berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang sesuai sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang dikumpulkan dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Menambahkan anotasi bergelombang

Buat anotasi bergelombang di halaman 1, konfigurasikan judul dan warnanya, lalu simpan PDF yang telah diperbarui.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF input.
1. Dapatkan [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pertama dan buat [SquigglyAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squigglyannotation/) dengan koordinat yang diberikan.
1. Konfigurasikan properti anotasi yang ditampilkan dalam contoh.
1. Tambahkan melalui [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SquigglyAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto squigglyAnnotation = MakeObject<SquigglyAnnotation>(
            page,
            MakeObject<Rectangle>(67, 317, 261, 459, true));
    squigglyAnnotation->set_Title(u"John Smith");
    squigglyAnnotation->set_Color(Color::get_Blue());

    page->get_Annotations()->Add(squigglyAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan anotasi bergelombang

Temukan anotasi bergelombang pada halaman pertama dan cetak persegi batasnya.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lakukan iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filter the annotations using [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Baca kotak yang cocok [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) dan cetak.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Menghapus anotasi bergelombang

Kumpulkan anotasi bergelung pada halaman pertama, lalu hapus objek yang telah dikumpulkan. Koleksi tersebut tidak dimodifikasi selama iterasi.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasikan melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan saring berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang sesuai sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang dikumpulkan dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Menambahkan anotasi coret

Buat anotasi coretan pada halaman 1, konfigurasikan judul, subjek, bendera, dan warnanya, lalu simpan PDF yang telah diperbarui.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). dengan input PDF.
1. Dapatkan [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pertama dan buat [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) dengan koordinat yang diberikan.
1. Konfigurasikan properti anotasi yang ditampilkan dalam contoh.
1. Tambahkan melalui [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    strikeoutAnnotation->set_Title(u"Aspose User");
    strikeoutAnnotation->set_Subject(u"Inserted text 1");
    strikeoutAnnotation->set_Flags(AnnotationFlags::Print);
    strikeoutAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(strikeoutAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan anotasi strikeout

Temukan anotasi strikeout pada halaman pertama dan cetak persegi bounding-nya.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Saring anotasi menggunakan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Baca persegi panjang [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) yang cocok dan cetak.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Menghapus anotasi coretan garis

Kumpulkan anotasi strikeout pada halaman pertama, lalu hapus objek yang dikumpulkan. Koleksi tidak dimodifikasi selama enumerasi.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan saring berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang sesuai sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang dikumpulkan dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Menambahkan anotasi garis bawah

Buat anotasi garis bawah di halaman 1, konfigurasikan judul, subjek, bendera, dan warnanya, lalu simpan PDF yang telah diperbarui.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ambil [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) pertama dan buat [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) dengan koordinat yang diberikan.
1. Konfigurasikan properti anotasi yang ditampilkan dalam contoh.
1. Tambahkan melalui [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline 1");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan anotasi garis bawah

Cari anotasi garis bawah pada halaman pertama dan cetak persegi empat pembatasnya.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Saring anotasi menggunakan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Baca persegi panjang yang cocok [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) dan cetak mereka.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Menghapus anotasi garis bawah

Kumpulkan anotasi garis bawah pada halaman pertama, lalu hapus objek yang dikumpulkan. Koleksi tidak dimodifikasi selama enumerasi.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui koleksi halaman pertama [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan saring berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang sesuai sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang telah dikumpulkan dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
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

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Menghapus garis bawah berdasarkan judul

Kumpulkan dan hapus hanya anotasi garis bawah yang judulnya sama dengan "Aspose User".

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filter by [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) and cast matches to [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Periksa [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) Judul dan kumpulkan garis bawah yang cocok.
1. Hapus anotasi yang telah dikumpulkan dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineByTitleDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<UnderlineAnnotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            if (ua->get_Title() == u"Aspose User") {
                toDelete.push_back(ua);
            }
        }
    }
    for (auto ua : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(ua);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Menambahkan dan ratakan garis bawah

Buat garis bawah biru dan ratakan ke dalam konten halaman. Setelah diratakan, garis bawah tersebut tidak lagi berupa anotasi garis bawah yang dapat diedit.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat dan konfigurasikan sebuah [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Tambahkan dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Panggil [Annotation::Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/flatten/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineFlattenAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline to Flatten");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    underlineAnnotation->Flatten();

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan fragmen teks bergaris bawah

Ambil potongan teks yang dicakup oleh anotasi garis bawah di halaman 1 dan cetak masing-masing potongan teks.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). dengan input PDF.
1. Cast matching annotations to [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Hubungi [GetMarkedTextFragments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtextfragments/) dan baca setiap [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void TextUnderlineMarkedFragmentsGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Underline) {
                auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
                for (auto fragment : ua->GetMarkedTextFragments()) {
                    std::cout << "Fragment text: " << fragment->get_Text() << std::endl;
                }
            }
        }
    }

} // namespace WorkingWithAnnotations::Text
```

## Mendapatkan teks bergaris bawah

Saring anotasi garis bawah di halaman 1 dan cetak teks yang dicakup oleh setiap anotasi.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filter by [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) and cast each match to [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Panggil [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtext/) dan cetak teks yang dikembalikan.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineMarkedTextGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            std::cout << "Marked text: " << ua->GetMarkedText() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Menambahkan garis bawah dengan poin kuad

Buat garis bawah yang dapat dicetak berwarna biru dan tetapkan secara eksplisit empat titik kuadran dari persegi panjang anotasi.

1. Buka PDF input dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat sebuah [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) dan konfigurasikan judul, subjek, tanda cetak, dan warnanya.
1. Atur segiempat melalui [TextMarkupAnnotation::set_QuadPoints()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/set_quadpoints/).
1. Tambahkan objek anotasi dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineWithQuadPointsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto rect = MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1), rect);
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline with Quad Points");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());
    underlineAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
            MakeObject<Point>(rect->get_LLX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_URY()),
            MakeObject<Point>(rect->get_LLX(), rect->get_URY())
    }));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```
