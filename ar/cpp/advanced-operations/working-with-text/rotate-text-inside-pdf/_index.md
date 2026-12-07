---
title: تدوير نص PDF في C++
linktitle: تدوير النص
type: docs
weight: 50
url: /ar/cpp/rotate-text-inside-pdf/
description: تدوير قطع نص PDF الفردية والفقرات بأكملها باستخدام TextBuilder وفقرة الصفحة في C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: التحكم في دوران قطع نص PDF والفقرات في C++
Abstract: إنشاء نص PDF مُدوَّر باستخدام TextFragmentState و TextParagraph. قارن القطع الموضوعة، وأسطر الفقرات المدارة فرديًا، وتدفق فقرة الصفحة، ودوران الفقرات متعددة الأسطر كاملةً.
---

تطبيق الدوران على جزء عبر TextState الخاص به أو تدوير TextParagraph كامل. تقوم هذه الأمثلة بإنشاء مستندات جديدة بنص مدور؛ فهي لا تدور النص الموجود في ملف PDF المدخل.

## قبل أن تبدأ

قم بتكوين مشروع C++ باستخدام Aspose.PDF for C++ وتطبيق الترخيص الخاص بك إذا كان متاحًا. المقاطع البرمجية هي وظائف مستقلة تم تعديلها من الأمثلة المرفقة: تم إزالة رأس المشروع المثال وتأهيل مساحة الاسم، بينما تم الحفاظ على عمليات PDF. قم بتضمين رؤوس الملفات الموضحة مع كل وظيفة واستدعها من تطبيقك. وظائف المساعدة، عند الحاجة، مدرجة في نفس الكتلة.

مرّر مسار PDF الوجهة ك `outputFile`. معظم الدوال تنشئ نصها الخاص ولا تستخدم `inputFile`; الاستثناءات التي تقرأ النصوص أو الصور أو الخطوط موصوفة أدناه. تأكد من أن الخطوط المذكورة في كل مثال متاحة.

واجهات برمجة التطبيقات الرئيسية المستخدمة هنا هي [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).

## تدوير مقتطفات النص

### تدوير القطع المتموضعة باستخدام TextBuilder

أنشئ ثلاثة أجزاء في مواضع أفقية مختلفة. اترك الجزء الأول غير مدور وافرد الجزأين التاليين بزاويتين 45 و 90 درجة، ثم أضف كلًّا منهما باستخدام TextBuilder.

1. أنشئ صفحة وحدد مواضع وخطوط ثلاثة أجزاء نصية.
1. احتفظ بالجزء الأول غير مدور واضبط دوران الأجزاء الأخرى إلى 45 و 90 درجة.
1. ألحق كل جزء بـ [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### تدوير سطور الفقرة الفردية

إضافة ثلاث شظايا إلى فقرة عند (200, 600). تدوير الشظية الأولى بمقدار 45 درجة والثالثة بمقدار -45 درجة مع إبقاء الشظية الوسطى غير مدورة.

1. أنشئ صفحة وتحديد موضع a [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) عند (200, 600).
1. دوّر الجزء الأول والثالث بزاوية 45 و -45 درجة واترك الجزء الأوسط دون تدوير.
1. أضف الأجزاء الثلاثة كخطوط وأضف الفقرة باستخدام [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### دوّر المقاطع في تدفق فقرة الصفحة

أضف ثلاثة مقاطع مباشرة إلى فقرات الصفحة. اترك الأول غير مدوَّر واضبط دوران 315 و270 درجة على المقطعين الآخرين.

1. أنشئ [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) وقم بتنسيق ثلاثة مقاطع نصية.
1. احتفظ بالجزء الأول غير مُدوَّر واضبط باقي الدورات إلى 315 و270 درجة.
1. أضف المقاطع مباشرة إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## تدوير الفقرات بأكملها

### تدوير الفقرات متعددة الأسطر

استخدم المساعد rotatedLine المضمن لإنشاء ثلاث خطوط منسقة لكل فقرة. ارسم أربع فقرات عند (200, 600)، مدّولة بزاوية 45، 135، 225، و315 درجة.

1. أنشئ صفحة واستخدامها `rotatedLine()` لبناء مقاطع نصية منسقة.
1. أنشئ أربعة فقرات في (200, 600) مع تدويرات بزاوية 45، 135، 225، و315 درجة.
1. أضف ثلاث أسطر إلى كل فقرة وأضف الفقرات بـ [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## مواضيع النص ذات الصلة

- [العمل مع النص](/pdf/ar/cpp/working-with-text/)
- [إضافة نص إلى PDF باستخدام C++](/pdf/ar/cpp/add-text-to-pdf-file/)
- [إضافة تلميحات إلى نص PDF في C++](/pdf/ar/cpp/pdf-tooltip/)
- [استخدم FloatingBox لتخطيط PDF في C++](/pdf/ar/cpp/floating-box/)
- [استبدال النص في PDF باستخدام C++](/pdf/ar/cpp/replace-text-in-pdf/)
- [البحث واستخراج نص PDF في C++](/pdf/ar/cpp/search-and-get-text-from-pdf/)
- [تنسيق نص PDF في C++](/pdf/ar/cpp/text-formatting-inside-pdf/)

لأنواع وأعضاء إضافية، راجع [مرجع API لـ Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/).
