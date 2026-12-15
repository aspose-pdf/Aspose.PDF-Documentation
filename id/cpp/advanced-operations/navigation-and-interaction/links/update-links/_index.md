---
title: Perbarui tautan PDF di C++
linktitle: Perbarui Tautan
type: docs
weight: 20
url: /id/cpp/update-links/
description: Ubah warna tautan PDF, ubah warna teks di wilayah tautan, dan perbarui URI tujuan web menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Modifikasi Penampilan dan Target URI Tautan PDF di C++
Abstract: Perbarui warna anotasi tautan, penampilan teks, dan tujuan web di halaman pertama menggunakan Aspose.PDF for C++. Contoh pengubahan warna teks memperluas persegi tautan dan mencari fragmen teks dalam wilayah yang dihasilkan.
---

Contoh-contoh ini memodifikasi tautan yang ada di halaman 1. Gunakan PDF yang berisi anotasi tautan; pembaruan URI hanya berlaku untuk tautan dengan GoToURIAction.

Konfigurasikan Aspose.PDF for C++ dan buat direktori keluaran sebelum menjalankan contoh-contoh yang menyimpan file. Cuplikan kode tetap mempertahankan include sumber, parameter fungsi, koordinat, dan pengaturan tindakan, dengan header runner proyek dihilangkan.

## Mengubah warna anotasi tautan

Atur setiap anotasi tautan pada halaman 1 menjadi merah. Meskipun bernama berkas tersebut, contoh ini hanya mengubah Warna; tidak mengubah lebar batas atau pengaturan garis putus-putus.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filter anotasi halaman 1 berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Konversikan objek yang cocok menjadi [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Setel [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/set_color/) anotasi menjadi merah.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateBorder(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            linkAnnotation->set_Color(Color::get_Red());
        }
    }

    document->Save(outputFile);
}
```

## Mengubah warna teks di wilayah tautan

Untuk setiap tautan halaman 1, perluas persegi panjangnya sebesar 2 satuan di setiap sisinya dan atur fragmen teks yang cocok menjadi merah. Kode ini memodifikasi persegi panjang anotasi secara langsung dan dapat menyertakan teks di sekitarnya.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan persegi panjang dari setiap anotasi Tautan melalui [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/).
1. Perluas koordinatnya melalui properti [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Buat [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) dan batasi dengan [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/).
1. Buka halaman 1 dan atur warna latar depan [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) setiap fragmen menjadi merah.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void LinkAnnotationUpdateTextColor(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            auto rect = annotation->get_Rect();
            rect->set_LLX(rect->get_LLX() - 2);
            rect->set_LLY(rect->get_LLY() - 2);
            rect->set_URX(rect->get_URX() + 2);
            rect->set_URY(rect->get_URY() + 2);
            absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(rect));
            absorber->Visit(document->get_Pages()->idx_get(1));
            for (const auto& textFragment : absorber->get_TextFragments()) {
                textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
            }
        }
    }

    document->Save(outputFile);
}
```

## Perbarui tujuan tautan web

Ubah target GoToURIAction yang sudah ada di halaman 1 menjadi https://www.aspose.com. Jenis tindakan tautan lainnya dilewati.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filter objek [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) pada halaman 1.
1. Periksa setiap tindakan untuk [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. Set [URI](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/set_uri/) ke URL pengganti.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateWebDestination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                action->set_URI(u"https://www.aspose.com");
            }
        }
    }
    document->Save(outputFile);
}
```
