---
title: العمل مع إجراءات PDF في C++
linktitle: الإجراءات
type: docs
weight: 20
url: /ar/cpp/actions/
description: إضافة إجراءات المستند والصفحة، أزرار التنقل، أزرار الطباعة والإخفاء، وإجراءات إرسال النموذج باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تكوين إجراءات PDF والأزرار التفاعلية في C++
Abstract: إنشاء مستند PDF وإجراءات الصفحات باستخدام Aspose.PDF for C++. تضيف الأمثلة أيضًا عناصر تحكم التنقل وأزرار للطباعة وإخفاء مربعات الاختيار وإرسال بيانات النموذج.
---

يتم تخزين إجراءات PDF في ملف الإخراج وتشغيلها عندما يتم تفعيلها في عارض يدعم ذلك. تشير أمثلة JavaScript والإرسال إلى خدمة محلية على http://localhost:3000. إضافة أو إزالة إجراءات الصفحات يتطلب ما لا يقل عن ثلاث صفحات إدخال.

قم بتهيئة مجموعة تطوير برامج Aspose.PDF for C++ وإنشاء دليل الإخراج قبل تشغيل الأمثلة التي تحفظ ملفًا. تحتفظ المقاطع البرمجية بملفات التضمين الأصلية، ومعاملات الدالة، والإحداثيات، وإعدادات الإجراء، مع حذف رأس مشغل المشروع.

## إضافة إجراءات JavaScript للمستند

قم بتعيين إجراءات JavaScript للفتح والحفظ والطباعة لملف PDF. على الرغم من اسم الدالة، فإن هذا المثال ينشئ كائنات JavascriptAction بدلاً من كائنات LaunchAction. ستستهدف عناوين URL خدمة محلية على http://localhost:3000.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/) لكل سكريبت launchURL.
1. عيّن المستند [OpenAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_openaction/).
1. عيّن BeforeSaving و BeforePrinting عبر [DocumentActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/documentactioncollection/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddLaunchActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_OpenAction(MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/open');"));
    document->get_Actions()->set_BeforeSaving(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/save');"));
    document->get_Actions()->set_BeforePrinting(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/print');"));

    document->Save(outputFile);
}
```

## إضافة إجراءات فتح وإغلاق الصفحة

يتطلب ما لا يقل عن ثلاث صفحات وتكوين الإجراءات على الصفحة 3. فتح تلك الصفحة يستخدم GoToAction مع وجهة XYZ؛ إغلاقها يستدعي عنوان URL محلي عبر JavaScript.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. تحقق من [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) احسب وأرجع إذا كان أقل من ثلاثة.
1. حدد الصفحة 3 وأنشئ a [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) مع [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/) عند التكبير 1.
1. عيّن OnOpen و OnClose عبر [PageActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddPageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    auto action = MakeObject<GoToAction>(page);
    action->set_Destination(MakeObject<XYZExplicitDestination>(page, 0, page->get_PageInfo()->get_Height(), 1));
    page->get_Actions()->set_OnOpen(action);
    page->get_Actions()->set_OnClose(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/page/3');"));

    document->Save(outputFile);
}
```

## إزالة إجراءات الصفحة

قم بإزالة الإجراءات المرفقة بالصفحة 3. إذا كان PDF يحتوي على أقل من ثلاث صفحات، اطبع رسالة وعُد دون الحفظ.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. تحقق من [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) عدد.
1. حدد الصفحة 3 واتصل [PageActionCollection::RemoveActions()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/removeactions/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void RemovePageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    page->get_Actions()->RemoveActions();

    document->Save(outputFile);
}
```

## إضافة أزرار تنقل الصفحات

أضف أزرار "الصفحة الأولى"، "الصفحة السابقة"، "الصفحة التالية"، و"الصفحة الأخيرة" إلى كل صفحة. تكون أزرار "الصفحة الأولى" و"الصفحة السابقة" للقراءة فقط في الصفحة الأولى؛ وتكون أزرار "الصفحة التالية" و"الصفحة الأخيرة" للقراءة فقط في الصفحة الأخيرة.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على المستند [Pages](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/).
1. أنشئ أربعة [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) الكائنات على كل صفحة وتكوين تسمياتهم ومظهرهم.
1. عيّن ReadOnly على حدود المستند عبر [Field](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/) الخصائص.
1. عيّن [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) الكائنات المقابلة [PredefinedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/predefinedaction/) القيم.
1. أضف الحقول باستخدام [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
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
using namespace Aspose::Pdf::Forms;

void AddNavigationButtons(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int totalPages = document->get_Pages()->get_Count();

    for (const auto& page : document->get_Pages()) {
        auto firstPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(10, 10, 110, 40, true));
        firstPageButton->set_PartialName(u"First Page");
        firstPageButton->set_Value(u"First Page");
        firstPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        firstPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        firstPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        firstPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::FirstPage));
        document->get_Form()->Add(System::StaticCast<Field>(firstPageButton));

        auto previousPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(120, 10, 220, 40, true));
        previousPageButton->set_PartialName(u"Previous Page");
        previousPageButton->set_Value(u"Previous Page");
        previousPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        previousPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        previousPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        previousPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::PrevPage));
        document->get_Form()->Add(System::StaticCast<Field>(previousPageButton));

        auto nextPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(230, 10, 330, 40, true));
        nextPageButton->set_PartialName(u"Next Page");
        nextPageButton->set_Value(u"Next Page");
        nextPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        nextPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        nextPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        nextPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::NextPage));
        document->get_Form()->Add(System::StaticCast<Field>(nextPageButton));

        auto lastPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(340, 10, 440, 40, true));
        lastPageButton->set_PartialName(u"Last Page");
        lastPageButton->set_Value(u"Last Page");
        lastPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        lastPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        lastPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        lastPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::LastPage));
        document->get_Form()->Add(System::StaticCast<Field>(lastPageButton));
    }

    document->Save(outputFile);
}
```

## إضافة زر طباعة

إنشاء زر طباعة على الصفحة 1 بحد وحدة واحدة وإجراء مسمى File_Print.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) في الصفحة 1.
1. عيّن [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) مع File_Print إلى حدث تحرير زر الفأرة.
1. اضبط [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) وأضف الحقل من خلال [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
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
using namespace Aspose::Pdf::Forms;

void AddNamedActionPrint(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto printButton = MakeObject<ButtonField>(page, rect);
    printButton->set_PartialName(u"printButton");
    printButton->set_Value(u"Print");
    printButton->get_Actions()->set_OnReleaseMouseBtn(
    MakeObject<NamedAction>(PredefinedAction::File_Print));

    auto border = MakeObject<Border>(printButton);
    border->set_Width(1);
    printButton->set_Border(border);

    document->get_Form()->Add(printButton, 1);
    document->Save(outputFile);
}
```

## إضافة زرًا لإخفاء مربعات الاختيار

قم بجمع حقول مربعات الاختيار وإنشاء زر إخفاء مربعات الاختيار في الصفحة 1. يستخدم الزر HideAction، رغم أن اسم الدالة المصدر يتضمن NamedAction.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اجمع الـ [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) كائنات من النموذج.
1. أنشئ [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) في الصفحة 1.
1. عيّن [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) استهداف التعليقات المجمعة التي تم تعيين علم الإخفاء لها إلى true.
1. أضف الزر مع [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/CheckboxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionHide(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto checkboxes = MakeObject<System::Collections::Generic::List<SharedPtr<Annotation>>>();
    for (const auto& field : document->get_Form()) {
        if (System::ExplicitCast<CheckboxField>(field)) {
            checkboxes->Add(System::ExplicitCast<WidgetAnnotation>(field));
        }
    }

    auto rect = MakeObject<Rectangle>(10, 410, 140, 440, true);
    auto hideButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    hideButton->set_PartialName(u"HideButton");
    hideButton->set_Value(u"Hide Checkboxes");
	auto checkboxArray = checkboxes->ToArray();
	auto hideAction = MakeObject<HideAction>(checkboxArray, true);
    hideButton->get_Actions()->set_OnReleaseMouseBtn(hideAction);

    document->get_Form()->Add(hideButton, 1);
    document->Save(outputFile);
}
```

## إضافة زر إرسال النموذج

إضافة زر إرسال مستهدف http://localhost:3000/submit. الإجراء يجمع بين علمي ExportFormat و SubmitCoordinates. إنشاء هذا PDF لا يرسل أي بيانات.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/).
1. اضبط عنوان URL [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) وقم بتعيينه للإجراء.
1. عيّن العلامات على [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/).
1. أنشئ [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), قم بتعيين الإجراء إلى حدث الإصدار الخاص به، وسجله باستخدام [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddSubmitAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    auto submitUrl = MakeObject<FileSpecification>();
    submitUrl->set_FileSystem(u"URL");
    submitUrl->set_Name(u"http://localhost:8080/submit");
    submitAction->set_Url(submitUrl);
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto submitButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    submitButton->set_PartialName(u"SubmitButton");
    submitButton->set_Value(u"Submit");
    submitButton->get_Actions()->set_OnReleaseMouseBtn(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
