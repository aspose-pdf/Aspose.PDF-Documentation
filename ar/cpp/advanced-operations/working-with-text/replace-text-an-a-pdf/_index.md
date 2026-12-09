---
title: استبدال النص في PDF باستخدام C++
linktitle: استبدال النص
type: docs
weight: 40
url: /ar/cpp/replace-text-in-pdf/
description: استبدال نص PDF والخطوط، وضبط تخطيط الاستبدال، وإزالة النص من المستندات أو الصفحات أو المناطق باستخدام C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: ابحث، استبدل، غيّر الحجم، وأزل نص PDF في C++
Abstract: قم بتعديل محتوى PDF الحالي باستخدام TextFragmentAbsorber و TextReplaceOptions. تغطي الأمثلة الاستبدال على مستوى المستند والبدلالات الإقليمية، وتغييرات الخط، وتلاؤم الاستبدال، وإزالة النص الظاهر أو غير الظاهر.
---

استخدم TextFragmentAbsorber لتحديد نص PDF الموجود وتحديث المقاطع المطابقة. قم بتكوين خيارات الاستبدال عندما يحتاج النص الجديد إلى ملاءمة مستطيل مختلف. تعمل هذه الأمثلة على محتوى النص بدلاً من النص المضمن في الصور الممسوحة ضوئياً.

## قبل أن تبدأ

قم بتكوين مشروع C++ باستخدام Aspose.PDF for C++ وتطبيق الترخيص الخاص بك إذا كان متاحًا. المقاطع البرمجية هي وظائف مستقلة تم تعديلها من الأمثلة المرفقة: تم إزالة رأس المشروع المثال وتأهيل مساحة الاسم، بينما تم الحفاظ على عمليات PDF. قم بتضمين رؤوس الملفات الموضحة مع كل وظيفة واستدعها من تطبيقك. وظائف المساعدة، عند الحاجة، مدرجة في نفس الكتلة.

مرّر مسار PDF الموجود كـ `inputFile`. الأمثلة التي تصل إلى الصفحة 2 تتطلب صفحتين على الأقل. مرّر مسار PDF الوجهة كـ `outputFile`.

واجهات برمجة التطبيقات الرئيسية المستخدمة هنا هي [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextReplaceOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/), [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).

## استبدال النص

### استبدال النص على جميع الصفحات

ابحث في كل صفحة عن العبارة الحرفية PDF واستبدل كل مطابقة بـ pdf، ثم احفظ المستند المعدّل.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأنشئ [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) للعبارة الحرفية `PDF`.
1. انتقل جميع الصفحات واضبط نص كل تطابق إلى `pdf`.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnAllPages(String inputFile, String outputFile)
{
    String searchPhrase = String(u"PDF");
    String replacePhrase = String(u"pdf");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        document->get_Pages()->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### استبدال النص في منطقة الصفحة

في الصفحة 1 فقط، قـم بتقييد البحث عن doc إلى المستطيل (300, 442, 500, 742) واستبدل المطابقات بـ DOC.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأنشئ [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) لكل `doc`.
1. استخدم [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) لتحديد البحث إلى (300, 442, 500, 742) على الصفحة 1.
1. عيّن نص كل جزء متطابق إلى `DOC`.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextInParticularPageRegion(String inputFile, String outputFile)
{
    String searchPhrase = String(u"doc");
    String replacePhrase = String(u"DOC");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        absorber->get_TextSearchOptions()->set_LimitToPageBounds(true);
        absorber->get_TextSearchOptions()->set_Rectangle(
            MakeObject<Aspose::Pdf::Rectangle>(300, 442, 500, 742, true));
        document->get_Pages()->idx_get(1)->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### ضبط عرض الاستبدال دون تعيين حجم الخط

خذ القطعة الأولى في الصفحة 1، حرك الحافة اليسرى للمستطيل إلى الداخل بمقدار 50 نقطة والحافة اليمنى إلى الداخل بمقدار 50 نقطة، وكرر نصها. المثال يستخدم AdjustSpaceWidth ولا يغيّر حجم الخط صراحةً.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واستخدم [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) للحصول على أول مقطع نصي في الصفحة 1.
1. حرك الطرفين الأفقيين لمستطيله إلى الداخل بمقدار 50 نقطة.
1. عيّن المستطيل و [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) في خيارات الاستبدال، ثم استبدل نص الجزء بنسختين منه.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftWithoutChangingFontSize(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto rectangle = fragment->get_Rectangle();
    rectangle->set_LLX(rectangle->get_LLX() + 50);
    rectangle->set_URX(rectangle->get_URX() - 50);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### استخدام مستطيل استبدال قائم على الصفحة

خذ القطعة الأولى في الصفحة 1 وقم بتعيين مستطيل استبدال مشتق من MediaBox الصفحة مع هوامش 20 نقطة من اليسار واليمين والأعلى. كرّر نص القطعة واستخدم AdjustSpaceWidth.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الجزء النصي الأول في الصفحة 1.
1. أنشئ مستطيلًا من الصفحة [MediaBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) مع هوامش 20 نقطة على اليسار واليمين والأعلى.
1. عيّن المستطيل و [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) في خيارات الاستبدال، ثم ضاعف نص الجزء.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto mediaBox = document->get_Pages()->idx_get(1)->get_MediaBox();
    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(
        mediaBox->get_LLX() + 20, mediaBox->get_LLY(),
        mediaBox->get_URX() - 20, mediaBox->get_URY() - 20);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### تحجيم النص البديل لملء المستطيل

خذ الجزء الأول في الصفحة 1، اضبط مستطيل الاستبدال إلى (100, 300, 512, 692)، وكرّر النص. استخدم ScaleToFill مع AdjustSpaceWidth.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الجزء النصي الأول في الصفحة 1.
1. عيّن حدود الاستبدال إلى (100, 300, 512, 692) واختر [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) و `ScaleToFill`.
1. استبدل نص الم fragment بنسختين منه.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### قلّص النص البديل ليناسب

خذ الجزء الأول في الصفحة 1 واحتفظ بالمستطيل الأصلي كحدود الاستبدال. قم بتكرار نصه ودمج ShrinkToFit مع AdjustSpaceWidth. كل مثال للجزء الأول يرمي استثناءً إذا كانت الصفحة لا تحتوي على أي أجزاء نصية.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الجزء النصي الأول في الصفحة 1.
1. استخدم المستطيل الأصلي للمقطع كحدود الاستبدال وحدد [ShrinkToFit](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) و `AdjustSpaceWidth`.
1. استبدل نص الم fragment بنسختين منه.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### استبدل العنصر النائب واضبط نمطه

ابحث في جميع الصفحات عن العنصر النائب الحرفي [Long_placeholder_Long_placeholder] واستبدله بـ John Smith, South Development Studio. اضبط الخط Calibri بحجم 12 نقطة ولون النص أزرق بحري. التنفيذ المقدم لا يحدد صراحةً إعادة تدفق الفقرة أو تعديل الاستبدال.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) و ابحث في جميع الصفحات عن العنصر النائب الحرفي `[Long_placeholder_Long_placeholder]`.
1. استبدل كل مطابقة بـ جون سميث، استوديو South Development.
1. عيّن النص البديل إلى خط Calibri بحجم 12 نقطة باللون البحري.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AutomaticallyRearrangePageContents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"[Long_placeholder_Long_placeholder]"));
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->set_Text(String(u"John Smith, South Development Studio"));
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Calibri")));
        textFragment->get_TextState()->set_FontSize(12);
        textFragment->get_TextState()->set_ForegroundColor(Color::get_Navy());
    }

    document->Save(outputFile);
}
```

### استبدال التطابقات في التعبير العادي

في الصفحة 1، ابحث عن القيم التي تتطابق مع أربعة أرقام، شرطة، وأربعة أرقام. استبدلها بـ ABC1-2XZY وطبّق خط Verdana، اللون الأزرق للنص، وخلفية خضراء فاتحة.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وتمكين البحث باستخدام التعبير النمطي لأربعة أرقام، شرطة، وأربعة أرقام أخرى.
1. انتقل إلى الصفحة 1 واستبدل كل تطابق بـ `ABC1-2XZY`.
1. طبق Verdana، لون أمامي أزرق، وخلفية خضراء فاتحة على كل استبدال.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextBasedOnRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d{4}-\\d{4}")));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    document->get_Pages()->idx_get(1)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->set_Text(String(u"ABC1-2XZY"));
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        fragment->get_TextState()->set_FontSize(12);
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_BackgroundColor(Color::get_LightGreen());
    }

    document->Save(outputFile);
}
```

## استبدال الخطوط وإزالة الخطوط غير المستخدمة

### استبدال خط محدد

ابحث في جميع الصفحات وقم بتغيير المقاطع التي يكون اسم الخط فيها يساوي Arial-BoldMT إلى Verdana فقط.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجمع مقاطع النص من جميع الصفحات.
1. تحقق من اسم الخط لكل جزء وعيّن Verdana للأجزاء باستخدام `Arial-BoldMT`.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        if (String(u"Arial-BoldMT") == fragment->get_TextState()->get_Font()->get_FontName())
        {
            fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        }
    }

    document->Save(outputFile);
}
```

### استبدال الخطوط وإزالة الموارد غير المستخدمة

إنشاء TextEditOptions مع RemoveUnusedFonts، زيارة جميع الصفحات، وتغيير خط كل جزء تم العثور عليه إلى Times New Roman. هذا المثال يستبدل الخطوط أيضًا؛ إنه ليس مجرد عملية تنظيف موارد.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأنشئ [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) مع [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) تعيين لإزالة الخطوط غير المستخدمة.
1. انتقل كل صفحة واضبط الخط لكل جزء تم جمعه إلى Times New Roman.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextEditOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveUnusedFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<TextEditOptions>(TextEditOptions::FontReplace::RemoveUnusedFonts);
    auto absorber = MakeObject<TextFragmentAbsorber>(options);
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    }

    document->Save(outputFile);
}
```

## إزالة النص

### إزالة النص من المستند

استدعِ RemoveAllText مع المستند لإزالة محتوى النص عبر جميع الصفحات، ثم احفظ النتيجة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّر المستند إلى [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/) لإزالة النص من جميع الصفحات.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document);
    document->Save(outputFile);
}
```

### إزالة النص من صفحة واحدة

استدعِ RemoveAllText للصفحة 1 فقط. الصفحات الأخرى لا تُمرَّر إلى طريقة الإزالة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واسترجع الصفحة 1.
1. مرّر تلك الصفحة إلى [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```

### إزالة النص من منطقة الصفحة

إزالة النص من المستطيل (10, 200, 120, 600) في الصفحة 1. المثال لا يزيل كل محتوى الصفحة ولا يعالج صفحات أخرى.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واسترجع الصفحة 1.
1. مرّر الصفحة 1 والمستطيل (10, 200, 120, 600) إلى [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1),
                            MakeObject<Aspose::Pdf::Rectangle>(10, 200, 120, 600, true));
    document->Save(outputFile);
}
```

### إزالة مقاطع النص غير المرئية

قم بزيارة جميع الصفحات مع ضبط تعديل الاستبدال على None. اضبط نص المقطع إلى String::Empty فقط عندما تكون علامة TextState::Invisible صحيحة. هذا لا يستهدف كل شكل ممكن للمحتوى المخفي.

1. افتح PDF كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) و قم بتكوين [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) مع تعيين تعديل الاستبدال إلى `None`.
1. انتقل كل صفحة وتفقد كل جزء [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) علم.
1. عيّن نص المقاطع المحدَّدة كغير مرئية إلى `String::Empty`.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveHiddenText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextFragmentAbsorber>();
    textAbsorber->set_TextReplaceOptions(
        MakeObject<TextReplaceOptions>(TextReplaceOptions::ReplaceAdjustment::None));
    document->get_Pages()->Accept(textAbsorber);

    for (auto &fragment : textAbsorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_Invisible())
        {
            fragment->set_Text(String::Empty);
        }
    }

    document->Save(outputFile);
}
```

## مواضيع النص ذات الصلة

- [العمل مع النص](/pdf/ar/cpp/working-with-text/)
- [إضافة نص إلى PDF باستخدام C++](/pdf/ar/cpp/add-text-to-pdf-file/)
- [إضافة تلميحات إلى نص PDF في C++](/pdf/ar/cpp/pdf-tooltip/)
- [استخدم FloatingBox لتخطيط PDF في C++](/pdf/ar/cpp/floating-box/)
- [تدوير نص PDF في C++](/pdf/ar/cpp/rotate-text-inside-pdf/)
- [البحث واستخراج نص PDF في C++](/pdf/ar/cpp/search-and-get-text-from-pdf/)
- [تنسيق نص PDF في C++](/pdf/ar/cpp/text-formatting-inside-pdf/)

لأنواع وأعضاء إضافية، راجع [مرجع API لـ Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/).
