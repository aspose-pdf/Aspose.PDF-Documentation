---
title: Anotaciones de medios en C++
linktitle: Anotaciones de medios
type: docs
weight: 40
url: /es/cpp/media-annotations/
description: Crear e inspeccionar anotaciones de sonido, pantalla, medios enriquecidos y 3D de PDF y eliminar anotaciones de medios enriquecidos usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Incrustar anotaciones de sonido, video y 3D PDF en C++
Abstract: Cree anotaciones de sonido, pantalla, medios enriquecidos y 3D con Aspose.PDF for C++. Los ejemplos también inspeccionan tipos de anotaciones multimedia y rectángulos y eliminan anotaciones de medios enriquecidos, con detalles sobre activos de reproductor externos y soporte del visor.
---

Utilice los siguientes ejemplos para crear objetos de anotación multimedia e inspeccionar anotaciones multimedia existentes. La reproducción y la interacción 3D dependen del visor PDF y de sus funciones compatibles.

El ejemplo de medios enriquecidos utiliza un reproductor Adobe SWF externo y archivos de skin. Establezca pathToAdobeApp a su ubicación y proporcione el video MP4 y la imagen de póster en mediaDir. El ejemplo conserva la configuración del reproductor heredado del origen; crear el PDF no verifica la reproducción.

Los fragmentos conservan los espacios de nombres de ejemplo y los archivos de inclusión. Asumen que el SDK de Aspose.PDF for C++ está configurado. Las funciones que abren un PDF existente generalmente usan su primera página; proporcione un PDF que contenga el texto, anotaciones o recursos multimedia esperados. Las coordenadas se toman de los fixtures suministrados y deben ajustarse para otros documentos.

## Agregar una anotación 3D

Crea un nuevo PDF que contenga un modelo 3D con iluminación CAD, renderizado sólido y dos vistas nombradas: Superior e Izquierda.

1. Cree un PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cargue modelFile en [PDF3DContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dcontent/) y crear [PDF3DArtwork](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dartwork/).
1. Configure la iluminación y el renderizado y agrega dos [PDF3DView](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dview/) objetos usando matrices de transformación.
1. Cree un [PDF3DAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dannotation/) en una nueva página y establece su borde, vista predeterminada, banderas y su nombre.
1. Añádelo con [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Obtener anotaciones multimedia

Imprima el nombre del tipo y el rectángulo de las anotaciones Screen, Sound y RichMedia en la primera página. Este filtro no incluye anotaciones 3D.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través de [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre por Pantalla, Sonido o RichMedia usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Imprima cada tipo y rectángulo coincidente [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/).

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

## Agregar una anotación de medio enriquecido

Cree una nueva página con una anotación de video MP4, un póster y transmisiones personalizadas de reproductor Adobe y skin. Mantenga las transmisiones activas a través de Save().

1. Cree un PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/) en una nueva página.
1. Abra el reproductor, la piel, el póster y las transmisiones de video.
1. Establezca el reproductor personalizado, las variables Flash, los datos de la piel, el póster y el contenido de video a través de [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/).
1. Establezca el contenido de video y haz clic en activación, luego llama a [Update()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/update/).
1. Añada la anotación con [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Eliminar anotaciones de medios enriquecidos

Recopile anotaciones de medios enriquecidos en la primera página, luego elimine los objetos recopilados. La colección no se modifica durante la enumeración.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itera a través de la colección de la primera página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) y filtra por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Recopila las anotaciones coincidentes antes de modificar la colección.
1. Elimine cada anotación recopilada con [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Agregar una anotación en pantalla

Crea un nuevo PDF de una página y adjunta una anotación de pantalla usando la ruta del archivo multimedia suministrada.

1. Cree un PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregue una página a través de [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [ScreenAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/screenannotation/) con un rectángulo y mediaFile.
1. Añádelo con [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Agregar una anotación de sonido

Cargue file_example_WAV_1MG.wav del directorio de entrada PDF y añada una anotación de sonido azul con una ventana emergente en la página 1.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ubique el archivo WAV junto al input PDF.
1. Cree un [SoundAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/soundannotation/) y establece su título, asunto y color.
1. Adjunta un [PopupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/popupannotation/).
1. Agregue la anotación de sonido con [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
