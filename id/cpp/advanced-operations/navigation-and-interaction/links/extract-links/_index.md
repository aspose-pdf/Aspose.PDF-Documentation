---
title: Ekstrak tautan PDF dalam C++
linktitle: Ekstrak Tautan
type: docs
weight: 30
url: /id/cpp/extract-links/
description: Baca lokasi anotasi tautan dan ekstrak URI tujuan web dari halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Baca Persegi Tautan PDF dan Tujuan Web dalam C++
Abstract: Periksa objek LinkAnnotation pada halaman pertama menggunakan Aspose.PDF for C++. Satu contoh mencetak lokasi tautan, sedangkan contoh lainnya menyaring objek GoToURIAction dan mencetak tujuan web mereka.
---

Contoh-contoh ini hanya membaca (read-only) pada halaman pertama dan mencetak hasil. Mereka tidak memindai semua halaman atau menyimpan PDF yang telah dimodifikasi.

Konfigurasikan SDK Aspose.PDF for C++ sebelum menjalankan contoh-contoh ini. Cuplikan kode tersebut mempertahankan include sumber, parameter fungsi, koordinat, dan pengaturan tindakan, dengan pengecualian header runner proyek.

## Membaca lokasi anotasi tautan

Periksa halaman 1 dan cetak indeks halaman serta persegi panjang dari setiap anotasi tautan. Contoh ini tidak mengekstrak teks yang terlihat dari tautan.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/). halaman pertama.
1. Saring berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) dan ubah objek yang cocok menjadi [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Cetak indeks halaman dan persegi panjang dari setiap [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>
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

void ExtractLinkAnnotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            std::cout << "Page: " << linkAnnotation->get_PageIndex()
            << ", location: " << linkAnnotation->get_Rect()->ToString() << std::endl;
        }
    }
}
```

## Mengekstrak tujuan web

Periksa tautan halaman 1 dan cetak hanya yang aksinya adalah GoToURIAction, termasuk setiap URI dan indeks halaman.

1. Buka PDF masukan menggunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Saring [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) halaman pertama untuk objek [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Periksa dan lakukan casting terhadap aksi ke [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. Cetak URI dari [get_URI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/get_uri/) dan indeks halaman tautan.

```cpp
#include <iostream>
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

void ExtractHyperlinks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                std::cout << "Page " << linkAnnotation->get_PageIndex() << ", URI:" << action->get_URI() << std::endl;
            }
        }
    }
}
```
