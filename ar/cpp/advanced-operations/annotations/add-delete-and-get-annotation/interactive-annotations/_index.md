---
title: التعليقات التوضيحية التفاعلية في C++
linktitle: التعليقات التوضيحية التفاعلية
type: docs
weight: 60
url: /ar/cpp/interactive-annotations/
description: أضف، وتفحص، واحذف روابط PDF وأنشئ تعليقات توضيحية على الخطوط، وأزرار تنقل، وزر طباعة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء روابط PDF وأزرار تنقل في C++
Abstract: تعرّف على كيفية إنشاء روابط URI، وفحص مستطيلات الروابط، وإزالة تعليقات الروابط باستخدام Aspose.PDF for C++. كما تضيف الأمثلة سطرًا يحتوي على نافذة منبثقة، وأزرار الصفحات السابقة والتالية، وزر طباعة باستخدام الإجراءات المسماة.
---

هذه الأمثلة تُنشئ روابط URI، سطرًا به نافذة منبثقة، أزرار تنقل الصفحات، وزر طباعة. تفعيل الروابط وإجراءات الأزرار يتطلب عارض PDF يدعم الإجراءات المقابلة.

تحتفظ المقاطع بالمساحات الاسمية للمثال وملفات التضمين. تفترض أن SDK الخاص بـ Aspose.PDF for C++ مُكوّن. الدوال التي تفتح PDF موجود عادةً تستخدم صفحته الأولى؛ قدّم ملف PDF يحتوي على النص المتوقع أو التعليقات أو موارد الوسائط. يتم أخذ الإحداثيات من التجهيزات المقدمة ويجب تعديلها للوثائق الأخرى.

## إضافة تعليقات الخط

إنشاء تعليق خط على الصفحة 1، وتكوين عنوانه، لونه، نمط البداية، نمط النهاية، عرضه، حدوده، نافذة الإظهار المنبثقة، ثم حفظ ملف PDF المحدث.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على الأول [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) وأنشئ [LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/) مع الإحداثيات الموفرة.
1. اضبط خصائص التعليق التوضيحي المعروضة في المثال.
1. أضفه من خلال [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineEnding.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

    void LineAnnotationAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto lineAnnotation = MakeObject<LineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(550, 93, 562, 439, true),
            MakeObject<Point>(556, 99),
            MakeObject<Point>(556, 443));

        lineAnnotation->set_Title(u"John Smith");
        lineAnnotation->set_Color(Color::get_Red());
        lineAnnotation->set_StartingStyle(LineEnding::OpenArrow);
        lineAnnotation->set_EndingStyle(LineEnding::OpenArrow);

        auto border = MakeObject<Border>(lineAnnotation);
        border->set_Width(3);
        lineAnnotation->set_Border(border);

        auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 124, 1021, 266, true));
        lineAnnotation->set_Popup(popup);

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(lineAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## إضافة رابط URI

ابحث عن أول ظهور لكلمة "file" في الصفحة 1 وضع رابط إلى https://www.aspose.com فوق مستطيله. يجب أن تحتوي الصفحة المصدر على هذا النص.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ابحث عن النص باستخدام [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. أنشئ [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) فوق الجزء المطابق الأول.
1. عيّن [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/) إلى الرابط.
1. أضف كائنات التعليقات التوضيحية باستخدام [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

    void LinkAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(u"file");
        document->get_Pages()->idx_get(1)->Accept(textFragmentAbsorber);

        auto phoneNumberFragment = textFragmentAbsorber->get_TextFragments()->idx_get(1);
        auto linkAnnotation = MakeObject<LinkAnnotation>(
            document->get_Pages()->idx_get(1),
            phoneNumberFragment->get_Rectangle());
        linkAnnotation->set_Action(MakeObject<GoToURIAction>(u"https://www.aspose.com"));

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(linkAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## احصل على تعليقات الارتباط

ابحث عن تعليقات الارتباط على الصفحة الأولى واطبع المستطيلات المحيطة بها.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على الصفحة الأولى [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) مجموعة.
1. صفِّ التعليقات التوضيحية باستخدام [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. اقرأ المطابقة [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) المستطيلات وطباعتها.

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

namespace WorkingWithAnnotationsExamples::Interactive {

void LinkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Interactive
```

## حذف تعليقات الروابط

اجمع تعليقات الروابط في الصفحة الأولى، ثم احذف الكائنات التي تم جمعها. لا يتم تعديل المجموعة أثناء العد.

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

namespace WorkingWithAnnotationsExamples::Interactive {

    void LinkDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        std::vector<SharedPtr<Annotation>> toDelete;
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Link) {
                toDelete.push_back(annotation);
            }
        }
        for (auto& annotation : toDelete) {
            document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## إضافة أزرار تنقل الصفحات

إلحاق صفحة، ثم إضافة أزرار "الصفحة السابقة" و"الصفحة التالية" إلى كل صفحة. كل زر يشغّل إجراءً مسمىً مسبقًا.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ألحق صفحة من خلال [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ كل [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) مع مستطيله، تسميته، ومظهره.
1. عيّن [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) للانتقال إلى الصفحة السابقة أو التالية.
1. تسجيل الأزرار مع [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

namespace WorkingWithAnnotationsExamples::Interactive {

void NavigationButtonsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->Add();

    struct ButtonConfig { String name; double xPos; PredefinedAction action; };
    const ButtonConfig buttonConfigs[] = {
        {u"Previous Page", 120.0, PredefinedAction::PrevPage},
        {u"Next Page", 230.0, PredefinedAction::NextPage}
    };
    for (auto& page : document->get_Pages()) {
        for (const auto& config : buttonConfigs) {
            auto rect = MakeObject<Rectangle>(config.xPos, 10.0, config.xPos + 100, 40.0, true);
            auto button = MakeObject<ButtonField>(page, rect);
            button->set_PartialName(config.name);
            button->set_Value(config.name);
            button->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
            button->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
            button->get_Actions()->set_OnReleaseMouseBtn(MakeObject<NamedAction>(config.action));
            document->get_Form()->Add(StaticCast<Field>(button));
        }
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Interactive
```

## إضافة زر طباعة

إنشاء ملف PDF بصفحة واحدة مع زر يطلب إجراء الطباعة في العارض عند تحريره.

1. أنشئ ملف PDF مع [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة من خلال [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) وضع تسميته والحدود.
1. عيّن [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) استخدام File_Print.
1. أضف الحقل باستخدام [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

namespace WorkingWithAnnotationsExamples::Interactive {

    void PrintButtonAdd(System::String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        auto rect = MakeObject<Rectangle>(72, 748, 164, 768, true);
        auto printButton = MakeObject<ButtonField>(page, rect);
        printButton->set_AlternateName(u"Print current document");
        printButton->set_Color(Color::get_Black());
        printButton->set_PartialName(u"printBtn1");
        printButton->set_Value(u"Print Document");
        printButton->get_Actions()->set_OnReleaseMouseBtn(
            MakeObject<NamedAction>(PredefinedAction::File_Print));

        auto border = MakeObject<Border>(printButton);
        border->set_Style(BorderStyle::Solid);
        border->set_Width(2);
        printButton->set_Border(border);

        printButton->get_Characteristics()->set_Border(Color::get_Blue()->ToRgb());
        printButton->get_Characteristics()->set_Background(Color::get_LightBlue()->ToRgb());

        document->get_Form()->Add(StaticCast<Field>(printButton));
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```
