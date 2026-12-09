---
title: استخدم FloatingBox لتخطيط PDF في C++
linktitle: استخدام FloatingBox
type: docs
weight: 30
url: /ar/cpp/floating-box/
description: إنشاء حاويات FloatingBox مع حدود، أعمدة، ألوان خلفية، إزاحات، ومحاذاة في مستندات PDF باستخدام C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: ابنِ حاويات نصية عائمة وتنسيقات أعمدة في C++
Abstract: ضع النص داخل حاويات FloatingBox باستخدام Aspose.PDF for C++. قم بتكوين الحدود وعروض الأعمدة والمسافات وألوان الخلفية والتموضع المطلق والمحاذاة الأفقية والرأسية.
---

تقوم FloatingBox بتجميع الفقرات داخل حاوية قابلة للتكوين. استخدمها لكتل النص ذات الحدود، وتخطيطات الأعمدة، والخلفيات، ومحتوى الصفحة الموضَّع. كل مثال أدناه ينشئ مستند PDF جديد.

## قبل أن تبدأ

قم بتكوين مشروع C++ باستخدام Aspose.PDF for C++ وتطبيق الترخيص الخاص بك إذا كان متاحًا. المقاطع البرمجية هي وظائف مستقلة تم تعديلها من الأمثلة المرفقة: تم إزالة رأس المشروع المثال وتأهيل مساحة الاسم، بينما تم الحفاظ على عمليات PDF. قم بتضمين رؤوس الملفات الموضحة مع كل وظيفة واستدعها من تطبيقك. وظائف المساعدة، عند الحاجة، مدرجة في نفس الكتلة.

مرّر مسار PDF الوجهة ك `outputFile`. معظم الدوال تنشئ نصها الخاص ولا تستخدم `inputFile`; الاستثناءات التي تقرأ النصوص أو الصور أو الخطوط موصوفة أدناه. تأكد من أن الخطوط المذكورة في كل مثال متاحة.

واجهات برمجة التطبيقات الرئيسية المستخدمة هنا هي [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## استخدام Basic FloatingBox

### إنشاء حاوية نصية ذات حدود

إنشاء FloatingBox بحجم 400 × 30 نقطة مع حد أخضر داكن، وتعطيل التكرار، وإضافة مقطع نصي قبل إضافة الصندوق إلى فقرات الصفحة.

1. أنشئ صفحة ونقطة بحجم 400×30 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) مع حد أخضر داكن.
1. عطّل تكرار الصندوق، أضف مقطع نص إلى الصندوق، وأضف الصندوق إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## دعم الأعمدة المتعددة

### تدفق النص إلى ثلاثة أعمدة

احسب عرض الأعمدة من عرض الصفحة والهوامش والفواصل ذات 10 نقاط. قم بتكوين ثلاثة أعمدة على FloatingBox متكرر وأضف عشر نسخ من الفقرة المرفقة.

1. أنشئ صفحة وحساب عرض الأعمدة من عرض الصفحة والهوامش والفواصل ذات 10 نقاط.
1. اضبط متكرر [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) مع ثلاثة أعمدة والعرض والمسافات المحسوبة.
1. أضف عشر نسخ من الفقرة إلى الصندوق وأضف الصندوق إلى الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### بدء كل فقرة في عمود

استخدم إعداد الأعمدة الثلاثة نفسه وقم بتعيين IsFirstParagraphInColumn على كل fragment مضاف لإجبار بدء العمود.

1. أنشئ صفحة وتكوين تكرار [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) مع ثلاثة أعمدة مفصولة بفواصل 10 نقاط.
1. مكّن [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) على كل جزء قبل إضافته إلى الصندوق.
1. أضف الصندوق إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## الخلفية والتموضع

### تعيين لون الخلفية

إنشاء صندوق بحجم 400 × 30 نقطة بخلفية خضراء فاتحة وتعطيل التكرار.

1. أنشئ صفحة ونقطة بحجم 400×30 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) بخلفية خضراء فاتحة.
1. عطّل التكرار، أضف النص إلى الصندوق، وأضف الصندوق إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### ضع صندوقًا مع الإزاحات

عيّن قيمة الأعلى إلى 45 واليسار إلى 15، اختر التموضع المطلق، وأضف الصندوق المحاط بإطار بين قطعتين نصيتين عاديتين.

1. أنشئ مع حدود [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) وأضف مقطع نصي إليه.
1. اضبط `Top` إلى 45, `Left` إلى 15، ووضع التموضع إلى `Absolute`.
1. أدرج الصندوق بين جزئي نص في فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### محاذاة الحاويات العائمة

إنشاء ثلاثة صناديق ذات حدود بحجم 100 × 100 نقطة ومحاذاة إلى اليمين. قارن المحاذاة العمودية السفلية والوسطى والعليا.

1. أنشئ [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) و ثلاث صناديق ذات حدود 100×100 نقطة مع نص.
1. حاذِ الصناديق إلى اليمين واضبط المحاذاة العمودية إلى الأسفل، الوسط، والأعلى على التوالي.
1. أضف جميع الصناديق الثلاثة إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## مواضيع النص ذات الصلة

- [العمل مع النص](/pdf/ar/cpp/working-with-text/)
- [إضافة نص إلى PDF باستخدام C++](/pdf/ar/cpp/add-text-to-pdf-file/)
- [إضافة تلميحات إلى نص PDF في C++](/pdf/ar/cpp/pdf-tooltip/)
- [استبدال النص في PDF باستخدام C++](/pdf/ar/cpp/replace-text-in-pdf/)
- [تدوير نص PDF في C++](/pdf/ar/cpp/rotate-text-inside-pdf/)
- [البحث واستخراج نص PDF في C++](/pdf/ar/cpp/search-and-get-text-from-pdf/)
- [تنسيق نص PDF في C++](/pdf/ar/cpp/text-formatting-inside-pdf/)

لأنواع وأعضاء إضافية، راجع [مرجع API لـ Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/).
