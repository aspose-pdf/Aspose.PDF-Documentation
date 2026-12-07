---
title: العمل مع مشغلات PDF في C++
linktitle: العمل مع المشغلات
type: docs
weight: 80
url: /ar/cpp/working-with-operators/
description: استخدم مشغلات PDF لإضافة الصور، وإزالة تعليمات الرسومات المحددة، ورسم XForms القابلة لإعادة الاستخدام مع Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: التحكم في تدفقات محتوى PDF وإعادة استخدام XForms في C++
Abstract: تعلم كيفية التعامل مع تدفقات محتوى الصفحات باستخدام Aspose.PDF for C++. توضح الأمثلة كيفية وضع صورة باستخدام حالة الرسومات وعوامل التحول، وإزالة عوامل رسم المسار المختارة، ورسم الصورة مرتين عبر XForm قابل لإعادة الاستخدام.
---

مُعاملات PDF هي تعليمات في تدفق المحتوى تتحكم في طريقة رسم النصوص والصور والرسومات المتجهية. يتيح Aspose.PDF for C++ هذه التعليمات عبر مجموعة الصفحة Contents والفئات الموجودة في مساحة الأسماء Aspose::Pdf::Operators.

استخدم المُعاملات عندما تحتاج إلى تحكم مباشر في تعليمات الرسم والتحويلات. توضح الأمثلة التالية تعديل الصفحة الأولى من ملف PDF موجود. كل دالة تقبل مسار PDF الإدخال ومسار PDF الإخراج.

## إضافة صورة باستخدام مُعاملات PDF

هذا المثال يحمل PDFOperators.jpg من نفس الدليل الذي يحتوي على ملف PDF الإدخال ويضيفه إلى موارد الصفحة الأولى. ثم يضيف المشغلات لرسم الصورة.

تُحافظ GSave على حالة الرسومات الحالية، وتقوم ConcatenateMatrix بتكبير وتحديد موضع الصورة، وتقوم Do برسم مورد الصورة المسمى، وتستعيد GRestore الحالة السابقة. يحدد المصفوفة وضعًا بحجم 100 × 100 مُترجمًا إلى (100, 100) في نظام الإحداثيات الحالي.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. افتح PDFOperators.jpg كتيار ملف.
1. احصل على الصفحة الأولى وأضف الصورة إليها [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/) مجموعة.
1. ألحق [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) للحفاظ على حالة الرسومات.
1. أضف [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) لتعيين مقياس الصورة وموقعها.
1. ألحق [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) مع اسم مورد الصورة المعاد.
1. أضف [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) لإعادة الحالة الرسومية.
1. احفظ ملف PDF الناتج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) وأغلق تدفق الصورة.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## إزالة عوامل الرسومات المحددة

يجمع هذا المثال عوامل Stroke و ClosePathStroke و Fill من تدفق محتوى الصفحة الأولى ويحذفها بعد التعداد. جمع العوامل أولاً يتجنب تعديل المجموعة أثناء التكرار عبرها.

يقوم المثال بإزالة هذه الأنواع من العوامل فقط من تدفق محتوى الصفحة. لا يقوم بإزالة موارد الصور، أو تعديل XForms بصورة متكررة، أو تغطية كل عامل رسم مسار. راجع النتيجة مقارنةً بالمستند الأصلي لأن تعليمات أخرى في التدفق لا تزال موجودة.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على الصفحة الأولى [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) مجموعة.
1. أنشئ قائمة لاحتواء [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) الكائنات التي سيتم إزالتها.
1. مرّ على عناصر تدفق المحتوى واجمع العوامل [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/), [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/), و [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/).
1. استدعِ [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) لإزالة العوامل المجموعة من [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. احفظ ملف PDF المحدث باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## ارسم XForm قابل لإعادة الاستخدام على صفحة

XForm هو كائن XObject للنموذج يمكن تدفق محتواه أن يُرسم أكثر من مرة. يخلق هذا المثال XForm يحتوي على sample-cover.jpg ويرسمه مرتين على الصفحة الأولى.

يجب أن يكون ملف الصورة في نفس الدليل مع ملف PDF الإدخال. تُقوِّم مصفوفة داخل النموذج الصورة إلى 200 × 200 وحدة. ثم تقوم عوامل تشغيل الصفحة بترجمة النموذج إلى (100, 500) و (100, 300)، مع إعادة استخدام نفس مورد النموذج.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) و تيار صورة sample-cover.jpg.
1. احصل على الصفحة الأولى وما لها [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) مجموعة.
1. أدرج [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) قبل محتوى الصفحة الحالي وألحق [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) بعده لعزل حالة الرسومات الخاصة به.
1. ألحق [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) لعمليات الرسم الجديدة.
1. أنشئ [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) مع [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) وتسجيله في الصفحة [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) مجموعة.
1. أضف الصورة إلى موارد النموذج باستخدام [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/).
1. أضف [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), و [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) إلى تدفق محتوى النموذج.
1. ارسم النموذج في كل موضع باستخدام منفصل [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), و [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) تسلسل.
1. استعادة حالة رسومات الصفحة.
1. احفظ ملف PDF الناتج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) وأغلق تدفق الصورة.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

