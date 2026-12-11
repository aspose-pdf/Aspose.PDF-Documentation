---
title: Anotasi media dalam C++
linktitle: Anotasi media
type: docs
weight: 40
url: /id/cpp/media-annotations/
description: Buat dan periksa PDF sound, layar, media kaya, dan anotasi 3D serta hapus anotasi media kaya menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Sematkan Suara, Video, dan 3D PDF Anotasi dalam C++
Abstract: Buat anotasi suara, layar, media kaya, dan 3D dengan Aspose.PDF for C++. Contoh-contoh juga memeriksa jenis anotasi multimedia dan persegi panjang serta menghapus anotasi media kaya, dengan detail tentang aset pemutar eksternal dan dukungan penampil.
---

Gunakan contoh berikut untuk membuat objek anotasi media dan memeriksa anotasi multimedia yang ada. Pemutaran dan interaksi 3D bergantung pada penampil PDF dan fitur yang didukungnya.

Contoh media kaya menggunakan pemutar Adobe SWF eksternal dan file skin. Atur pathToAdobeApp ke lokasi mereka dan sediakan video MP4 serta gambar poster di mediaDir. Contoh ini mempertahankan konfigurasi pemutar warisan dari sumber; pembuatan PDF tidak memverifikasi pemutaran.

Potongan kode mempertahankan namespace contoh dan file include. Mereka mengasumsikan bahwa Aspose.PDF for C++ telah dikonfigurasi. Fungsi yang membuka PDF yang ada biasanya menggunakan halaman pertamanya; sediakan PDF yang berisi teks, anotasi, atau sumber media yang diharapkan. Koordinat diambil dari fixture yang disediakan dan harus disesuaikan untuk dokumen lain.

## Menambahkan anotasi 3D

Buat PDF baru yang berisi model 3D dengan pencahayaan CAD, render solid, dan dua tampilan bernama: Top dan Left.

1. Buat PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Muat modelFile ke dalam [PDF3DContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dcontent/) dan buat [PDF3DArtwork](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dartwork/).
1. Konfigurasikan pencahayaan dan perenderan serta tambahkan dua objek [PDF3DView](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dview/) menggunakan matriks transformasi.
1. Buat sebuah [PDF3DAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dannotation/) pada halaman baru dan atur batasnya, tampilan default, flag, dan namanya.
1. Tambahkan itu dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <system/exceptions.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/DOM/Matrix3D.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DArtwork.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DContent.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DLightingScheme.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DRenderMode.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DView.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PDF3DViewArray.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Media {

    void Annotation3dAdd(System::String modelFile, System::String outputFile)
    {
        auto document = MakeObject<Document>();
        auto pdf3dContent = MakeObject<PDF3DContent>(modelFile);
        auto pdf3dArtwork = MakeObject<PDF3DArtwork>(document, pdf3dContent);
        pdf3dArtwork->set_LightingScheme(MakeObject<PDF3DLightingScheme>(LightingSchemeType::CAD));
        pdf3dArtwork->set_RenderMode(MakeObject<PDF3DRenderMode>(RenderModeType::Solid));

        auto topMatrix = MakeObject<Matrix3D>(
            1, 0, 0,
            0, -1, 0,
            0, 0, -1,
            0.10271, 0.08184, 0.273836);

        auto frontMatrix = MakeObject<Matrix3D>(
            0, -1, 0,
            0, 0, 1,
            -1, 0, 0,
            0.332652, 0.08184, 0.085273);

        pdf3dArtwork->get_ViewArray()->Add(MakeObject<PDF3DView>(document, topMatrix, 0.188563, u"Top"));
        pdf3dArtwork->get_ViewArray()->Add(MakeObject<PDF3DView>(document, frontMatrix, 0.188563, u"Left"));

        auto page = document->get_Pages()->Add();

        auto pdf3dAnnotation = MakeObject<PDF3DAnnotation>(
            page,
            MakeObject<Rectangle>(100, 500, 300, 700, true),
            pdf3dArtwork);

        pdf3dAnnotation->set_Border(MakeObject<Border>(pdf3dAnnotation));
        pdf3dAnnotation->SetDefaultViewIndex(1);
        pdf3dAnnotation->set_Flags(AnnotationFlags::NoZoom);
        pdf3dAnnotation->set_Name(System::IO::Path::GetFileName(modelFile));

        page->get_Annotations()->Add(pdf3dAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Media
```

## Mendapatkan anotasi multimedia

Cetak nama tipe dan persegi panjang anotasi Screen, Sound, dan RichMedia pada halaman pertama. Filter ini tidak termasuk anotasi 3D.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filter berdasarkan Layar, Suara, atau RichMedia menggunakan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Cetak setiap tipe [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) yang cocok dan persegi panjang.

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

namespace WorkingWithAnnotationsExamples::Media {

void MultimediaAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Screen
            || annotation->get_AnnotationType() == AnnotationType::Sound
            || annotation->get_AnnotationType() == AnnotationType::RichMedia) {
            const char* typeName = annotation->get_AnnotationType() == AnnotationType::Screen ? "Screen"
                : annotation->get_AnnotationType() == AnnotationType::Sound ? "Sound" : "RichMedia";
            std::cout << typeName << " [" << annotation->get_Rect()->ToString() << "]" << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Media
```

## Menambahkan anotasi media kaya

Buat halaman baru dengan anotasi video MP4, poster, serta aliran pemutar Adobe dan kulit khusus. Pertahankan aliran tetap hidup melalui Save().

1. Buat PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat sebuah [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/) di halaman baru.
1. Buka pemutar, kulit, poster, dan aliran video.
1. Atur pemutar khusus, variabel Flash, data skin, poster, dan konten video melalui [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/).
1. Atur konten video dan klik aktivasi, lalu panggil [Update()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/update/).
1. Tambahkan anotasi dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <system/io/path.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RichMediaAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Media {

    void RichMediaAnnotationsAdd(System::String mediaDir, System::String outputFile)
    {
        // Supply the Adobe multimedia player and skin files at this location.
        String pathToAdobeApp = u"C:\\Program Files (x86)\\Adobe\\Acrobat 2017\\Acrobat\\Multimedia Skins";
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();
        String videoName = u"file_example_MP4_480_1_5MG.mp4";
        String skinName = u"SkinOverAllNoFullNoCaption.swf";
        auto richMediaAnnotation = MakeObject<RichMediaAnnotation>(page, MakeObject<Rectangle>(100, 500, 300, 600, true));
        auto player = System::IO::File::OpenRead(System::IO::Path::Combine(pathToAdobeApp, u"Players\\Videoplayer.swf"));
        auto skin = System::IO::File::OpenRead(System::IO::Path::Combine(pathToAdobeApp, skinName));
        auto poster = System::IO::File::OpenRead(System::IO::Path::Combine(mediaDir, u"file_example_MP4_480_1_5MG_poster.jpg"));
        auto video = System::IO::File::OpenRead(System::IO::Path::Combine(mediaDir, videoName));
        richMediaAnnotation->set_CustomPlayer(player);
        richMediaAnnotation->set_CustomFlashVariables(u"source=" + videoName + u"&skin=" + skinName);
        richMediaAnnotation->AddCustomData(skinName, skin);
        richMediaAnnotation->SetPoster(poster);
        richMediaAnnotation->SetContent(videoName, video);
        richMediaAnnotation->set_Type(RichMediaAnnotation::ContentType::Video);
        richMediaAnnotation->set_ActivateOn(RichMediaAnnotation::ActivationEvent::Click);
        richMediaAnnotation->Update();
        page->get_Annotations()->Add(richMediaAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Media
```

## Menghapus anotasi media kaya

Kumpulkan anotasi media kaya pada halaman pertama, kemudian hapus objek yang dikumpulkan. Koleksi tidak dimodifikasi selama enumerasi.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterasi melalui halaman pertama koleksi [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) dan filter berdasarkan [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Kumpulkan anotasi yang cocok sebelum memodifikasi koleksi.
1. Hapus setiap anotasi yang terkumpul dengan [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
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

namespace WorkingWithAnnotationsExamples::Media {

void RichMediaAnnotationsDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : page->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::RichMedia) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        page->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Media
```

## Menambahkan anotasi layar

Buat sebuah PDF satu halaman baru dan lampirkan anotasi layar menggunakan jalur file media yang disediakan.

1. Buat sebuah PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan halaman melalui [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buat sebuah [ScreenAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/screenannotation/) dengan sebuah persegi panjang dan mediaFile.
1. Tambahkan itu dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ScreenAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Media {

void ScreenAnnotationWithMediaAdd(System::String mediaFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto screenAnnotation = MakeObject<ScreenAnnotation>(
            page,
            MakeObject<Rectangle>(170, 190, 470, 380, true),
            mediaFile);

    page->get_Annotations()->Add(screenAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Media
```

## Menambahkan anotasi suara

Muat file_example_WAV_1MG.wav dari direktori input PDF dan tambahkan anotasi suara biru dengan popup di halaman 1.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Temukan file WAV di samping input PDF.
1. Buat sebuah [SoundAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/soundannotation/) dan atur judul, subjek, serta warnanya.
1. Lampirkan [PopupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/popupannotation/).
1. Tambahkan anotasi suara dengan [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SoundAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Media {

void SoundAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto mediaFile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"file_example_WAV_1MG.wav");

    auto soundAnnotation = MakeObject<SoundAnnotation>(
            page,
            MakeObject<Rectangle>(20, 700, 60, 740, true),
            mediaFile);

    soundAnnotation->set_Color(Color::get_Blue());
    soundAnnotation->set_Title(u"John Smith");
    soundAnnotation->set_Subject(u"Sound Annotation demo");

    soundAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(20, 700, 60, 740, true)));

    page->get_Annotations()->Add(soundAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Media
```
