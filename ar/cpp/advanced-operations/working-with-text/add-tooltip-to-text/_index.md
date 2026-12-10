---
title: إضافة تلميحات إلى نص PDF في C++
linktitle: تلميح PDF
type: docs
weight: 20
url: /ar/cpp/pdf-tooltip/
description: أضف تلميحات إلى النص المُبحث في PDF واعرض حقل نص مخفي عند التحويم باستخدام حقول النموذج والإجراءات في C\u002B\u002B.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: أنشئ تلميحات نصية في PDF وحقول تحويم في C\u002B\u002B
Abstract: استخدم نتائج البحث النصي لتحديد موضع حقول النموذج التفاعلية فوق نص PDF. تُظهر الأمثلة تعيين تلميحات للأزرار وإرفاق إجراءات إظهار وإخفاء إلى حقل نصي للقراءة فقط.
---

إنشاء تلميحات نصية لملف PDF باستخدام حقول نموذجية موضوعة فوق النص المتطابق. تُنشئ هذه الأمثلة ملف PDF بصفحة واحدة، ثم تحفظه وتعيد فتحه للحصول على حدود النص، ومن ثم تُضيف الحقول التفاعلية. يعتمد سلوك التلميحات والتحويم على دعم عارض PDF لحقول النموذج والإجراءات.

## قبل أن تبدأ

قم بتكوين مشروع C++ باستخدام Aspose.PDF for C++ وتطبيق الترخيص الخاص بك إذا كان متاحًا. المقاطع البرمجية هي وظائف مستقلة تم تعديلها من الأمثلة المرفقة: تم إزالة رأس المشروع المثال وتأهيل مساحة الاسم، بينما تم الحفاظ على عمليات PDF. قم بتضمين رؤوس الملفات الموضحة مع كل وظيفة واستدعها من تطبيقك. وظائف المساعدة، عند الحاجة، مدرجة في نفس الكتلة.

مرّر مسار PDF الوجهة ك `outputFile`. معظم الدوال تنشئ نصها الخاص ولا تستخدم `inputFile`; الاستثناءات التي تقرأ النصوص أو الصور أو الخطوط موصوفة أدناه. تأكد من أن الخطوط المذكورة في كل مثال متاحة.

واجهات برمجة التطبيقات الرئيسية المستخدمة هنا هي [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## تلميحات نصية

### إضافة تلميحات إلى النص المُبحث

ابحث عن النص المُولَّد في جميع الصفحات وأنشئ كائنات ButtonField فوق المستطيلات المطابقة. ضع قيمة AlternateName إلى النص المختصر أو الطويل لتلميح الأداة وأضف الحقول إلى الصفحة 1، والتي هي الصفحة الوحيدة التي تم إنشاؤها في هذا المثال.

1. أنشئ وحفظ ملف PDF مكوّن من صفحة واحدة يحتوي على العبارات التي سيتم البحث عنها.
1. إعادة فتح ملف PDF واستخدام [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) للعثور على كلا العبارتين عبر المستند.
1. أنشئ [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) على كل تطابق، عيّن الخاص به `AlternateName` إلى نص تلميح الأدوات، وأضف الحقول إلى الصفحة 1.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### عرض كتلة نصية مخفية عند التحويم

ابحث عن العبارة المولدة واستخدم أول تطابق لها كعنصر مستطيل الزناد. أضف حقل TextBoxField مخفي وقابل للقراءة فقط على الصفحة 1 عند (100, 700, 220, 740)، ثم اربط كائنات HideAction بأحداث الزر OnEnter و OnExit لإظهار وإخفاء الحقل.

1. أنشئ وحفظ ملف PDF من صفحة واحدة يحتوي على عبارة المشغِّل.
1. إعادة فتح ملف PDF، والبحث عن العبارة باستخدام [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)، واستخدام أول تطابق كالمستطيل المشغِّل.
1. أضف مخفي، للقراءة فقط [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) إلى الصفحة 1 وضع [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) فوق المطابقة.
1. أرفق [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) الكائنات إلى زر `OnEnter` و `OnExit` الأحداث لإظهار وإخفاء مربع النص.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## مواضيع النص ذات الصلة

- [العمل مع النص](/pdf/ar/cpp/working-with-text/)
- [إضافة نص إلى PDF باستخدام C++](/pdf/ar/cpp/add-text-to-pdf-file/)
- [استخدم FloatingBox لتخطيط PDF في C++](/pdf/ar/cpp/floating-box/)
- [استبدال النص في PDF باستخدام C++](/pdf/ar/cpp/replace-text-in-pdf/)
- [تدوير نص PDF في C++](/pdf/ar/cpp/rotate-text-inside-pdf/)
- [البحث واستخراج نص PDF في C++](/pdf/ar/cpp/search-and-get-text-from-pdf/)
- [تنسيق نص PDF في C++](/pdf/ar/cpp/text-formatting-inside-pdf/)

لأنواع وأعضاء إضافية، راجع [مرجع API لـ Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/).
