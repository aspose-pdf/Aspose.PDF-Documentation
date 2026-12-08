---
title: Annotations multimédias en C++
linktitle: Annotations multimédias
type: docs
weight: 40
url: /fr/cpp/media-annotations/
description: Créer et inspecter PDF son, écran, médias enrichis et annotations 3D, et supprimer les annotations de médias enrichis en utilisant Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Intégrer le son, la vidéo et les annotations 3D PDF en C++
Abstract: Créer des annotations son, écran, médias enrichis et 3D avec Aspose.PDF for C++. Les exemples inspectent également les types d'annotations multimédias et les rectangles, et suppriment les annotations de médias enrichis, avec des détails sur les ressources de lecteur externes et la prise en charge par le visualiseur.
---

Utilisez les exemples suivants pour créer des objets d’annotation multimédia et inspecter les annotations multimédia existantes. La lecture et l’interaction 3D dépendent du visualiseur PDF et de ses fonctionnalités prises en charge.

L’exemple de média enrichi utilise un lecteur Adobe SWF externe ainsi que des fichiers de skin. Définissez pathToAdobeApp sur leur emplacement et fournissez la vidéo MP4 et l’image d’affichage dans mediaDir. L’exemple préserve la configuration héritée du lecteur à partir de la source ; la création de PDF ne vérifie pas la lecture.

Les extraits conservent les espaces de noms d’exemple et incluent les fichiers. Ils supposent que le Aspose.PDF for C++ est configuré. Les fonctions qui ouvrent un PDF existant utilisent généralement sa première page ; fournissez un PDF contenant le texte, les annotations ou les ressources multimédias attendus. Les coordonnées proviennent des fixtures fournis et doivent être ajustées pour les autres documents.

## Ajouter une annotation 3D

Créer un nouveau PDF contenant un modèle 3D avec éclairage CAD, rendu solide et deux vues nommées : Haut et Gauche.

1. Créez un PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chargez modelFile dans [PDF3DContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dcontent/) et créer [PDF3DArtwork](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dartwork/).
1. Configurez l’éclairage et le rendu, puis ajoutez deux objets [PDF3DView](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dview/) à l’aide de matrices de transformation.
1. Créez un [PDF3DAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dannotation/) sur une nouvelle page et définir sa bordure, sa vue par défaut, ses drapeaux et son nom.
1. Ajoutez-le avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

}
```

## Obtenir des annotations multimédia

Afficher le nom du type et le rectangle des annotations Écran, Son et Média enrichi sur la première page. Ce filtre n’inclut pas les annotations 3D.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtrez par Écran, Son ou RichMedia à l’aide de [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Imprimez chaque type [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) correspondant et le rectangle.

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

}
```

## Ajouter une annotation multimédia enrichie

Créer une nouvelle page avec une annotation vidéo MP4, une affiche, et des flux personnalisés pour le lecteur Adobe et son habillage. Maintenir les flux actifs via Save().

1. Créez un PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez une [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/) sur une nouvelle page.
1. Ouvrez le lecteur, la peau, l’affiche et les flux vidéo.
1. Définissez le lecteur personnalisé, les variables Flash, les données d’apparence, l’image d’affichage et le contenu vidéo via [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/).
1. Définissez le contenu vidéo et cliquer sur l’activation, puis appeler [Update()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/update/).
1. Ajoutez l’annotation avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

}
```

## Supprimer les annotations multimédia enrichies

Collectez les annotations multimédia riches sur la première page, puis supprimez les objets collectés. La collection n’est pas modifiée durant l’énumération.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Parcourez la collection de la première page [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) et filtrer par [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Récupérez les annotations correspondantes avant de modifier la collection.
1. Supprimez chaque annotation collectée avec [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

}
```

## Ajouter une annotation d’écran

Créer une nouvelle PDF d’une seule page et attacher une annotation d’écran à l’aide du chemin du fichier multimédia fourni.

1. Créez un PDF avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajoutez une page via [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez un [ScreenAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/screenannotation/) avec un rectangle et un mediaFile.
1. Ajoutez-le avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Enregistrez le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

}
```

## Ajouter une annotation sonore

Charger le fichier_example_WAV_1MG.wav à partir du répertoire d’entrée PDF et ajouter une annotation sonore bleue avec une fenêtre contextuelle sur la page 1.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Localisez le fichier WAV à côté de l’entrée PDF.
1. Créez un [SoundAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/soundannotation/) et définir son titre, son sujet et sa couleur.
1. Attachez un [PopupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/popupannotation/).
1. Ajoutez l'annotation sonore avec [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).}.
1. Sauvegarder le résultat avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

}
```
