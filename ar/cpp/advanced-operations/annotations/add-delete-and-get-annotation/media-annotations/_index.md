---
title: ملاحظات الوسائط في C++
linktitle: ملاحظات الوسائط
type: docs
weight: 40
url: /ar/cpp/media-annotations/
description: إنشاء وفحص تعليقات PDF الصوتية، وتعليقات الشاشة، وتعليقات الوسائط الغنية، وتعليقات 3D وحذف تعليقات الوسائط الغنية باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تضمين تعليقات PDF الصوتية، والفيديو، وتعليقات 3D في C++
Abstract: إنشاء تعليقات صوتية وشاشة ووسائط غنية وتعليقات ثلاثية الأبعاد باستخدام Aspose.PDF for C++. توضح الأمثلة أيضًا فحص أنواع تعليقات الوسائط المتعددة والمستطيلات وحذف تعليقات الوسائط الغنية، مع تفاصيل حول أصول المشغل الخارجي ودعم المشاهد.
---

استخدم الأمثلة التالية لإنشاء كائنات تعليقات وسائط وفحص التعليقات المتعددة الوسائط الموجودة. يعتمد تشغيل الوسائط والتفاعل ثلاثي الأبعاد على عارض PDF والميزات التي يدعمها.

يستخدم مثال الوسائط الغنية مشغّل Adobe SWF الخارجي وملفات السِكين. عيّن المتغيّر pathToAdobeApp إلى موقعهما وقدّم ملف الفيديو MP4 وصورة الملصق في mediaDir. يحافظ المثال على تكوين المشغّل القديم من المصدر؛ إنشاء ملف PDF لا يتحقق من تشغيله.

تحتفظ المقاطع بالمساحات الاسمية للمثال وملفات التضمين. تفترض أن SDK الخاص بـ Aspose.PDF for C++ مُكوّن. الدوال التي تفتح PDF موجود عادةً تستخدم صفحته الأولى؛ قدّم ملف PDF يحتوي على النص المتوقع أو التعليقات أو موارد الوسائط. يتم أخذ الإحداثيات من التجهيزات المقدمة ويجب تعديلها للوثائق الأخرى.

## إضافة تعليق ثلاثي الأبعاد

أنشئ ملف PDF جديد يحتوي على نموذج ثلاثي الأبعاد بإضاءة CAD وعرض صلب، ووجهتين مسمَّتين: أعلى ويسار.

1. أنشئ ملف PDF مع [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حمّل الملف modelFile في كائن من الفئة [PDF3DContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dcontent/) ثم أنشئ كائنًا من الفئة [PDF3DArtwork](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dartwork/).
1. اضبط الإضاءة والتصيير ثم أضف اثنين [PDF3DView](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dview/) الكائنات باستخدام مصفوفات التحويل.
1. أنشئ [PDF3DAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/pdf3dannotation/) على صفحة جديدة واضبط حدها، والعرض الافتراضي، والعلامات، والاسم.
1. أضفها مع [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## احصل على التعليقات المتعددة الوسائط

اطبع اسم النوع ومستطيل تعليقات Screen و Sound و RichMedia في الصفحة الأولى. لا يتضمن هذا الفلتر تعليقات 3D.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. صفِّ حسب الشاشة أو الصوت أو RichMedia باستخدام [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. اطبع كل ما يطابق [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) النوع والمستطيل.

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

## إضافة توضيح وسائط غنية

إنشاء صفحة جديدة مع توضيح فيديو MP4، ملصق، وتدفقات مشغل Adobe المخصصة ومظهر الجلد. حافظ على تشغيل التدفقات من خلال Save().

1. أنشئ ملف PDF مع [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/) في صفحة جديدة.
1. افتح المشغل، والجلد، والملصق، وتدفقات الفيديو.
1. اضبط المشغل المخصص، ومتغيرات الفلاش، وبيانات الواجهة، والملصق، ومحتوى الفيديو عبر [RichMediaAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/).
1. عيّن محتوى الفيديو وانقر على التفعيل، ثم استدعِ [Update()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/richmediaannotation/update/).
1. أضف التعليق باستخدام [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## حذف تعليقات الوسائط الغنية

قم بجمع تعليقات الوسائط المتعددة على الصفحة الأولى، ثم احذف الكائنات التي تم جمعها. لا يتم تعديل المجموعة أثناء التعداد.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على الصفحة الأولى [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) التجميع والتصفية حسب [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. اجمع التعليقات التوضيحية المطابقة قبل تعديل المجموعة.
1. احذف كل التعليقات التوضيحية التي تم جمعها باستخدام [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## إضافة تعليق على الشاشة

إنشاء ملف PDF بصفحة واحدة جديد وإرفاق تعليق شاشة باستخدام مسار ملف الوسائط المقدم.

1. أنشئ ملف PDF مع [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة من خلال [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [ScreenAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/screenannotation/) مع مستطيل و mediaFile.
1. أضفها مع [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## إضافة تعليقا صوتيًا

حمّل file_example_WAV_1MG.wav من دليل PDF الإدخال وأضف تعليقا صوتيًا أزرق مع نافذة منبثقة في الصفحة 1.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حدد موقع ملف WAV بجوار ملف PDF المدخل.
1. أنشئ [SoundAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/soundannotation/) وضع عنوانه، موضوعه، ولونه.
1. أرفق [PopupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/popupannotation/).
1. أضف التعليق الصوتي مع [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
