---
title: تنسيق نص PDF في C++
linktitle: تنسيق النص
type: docs
weight: 70
url: /ar/cpp/text-formatting-inside-pdf/
description: التحكم في تباعد نص PDF، إنشاء القوائم، إضافة الحواشي السفلية والحواشي الختامية، وتكوين تخطيط الصفحة والمسافات باستخدام C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: تنسيق تباعد PDF والقوائم والملاحظات وتخطيطات الصفحات في C++
Abstract: تنسيق النص باستخدام TextState و TextParagraph وواجهات برمجة تطبيقات التخطيط ذات الصلة. توضح الأمثلة تباعد الأسطر والحروف، القوائم النصية والقوائم التوسيمية، الحواشي السفلية والحواشي النهائية، المحتوى المضمن، الأعمدة، وإيقافات الجدولة المخصصة.
---

استخدم Aspose.PDF for C++ للتحكم في تباعد النص وإنشاء محتوى صفحة منظم. تقوم هذه الأمثلة بإنشاء مستندات جديدة تحتوي على قوائم وملاحظات وإعدادات التخطيط. للاطلاع على تنسيق الخطوط والألوان والحدود، راجع دليل إدراج النص.

## قبل أن تبدأ

قم بتكوين مشروع C++ باستخدام Aspose.PDF for C++ وتطبيق الترخيص الخاص بك إذا كان متاحًا. المقاطع البرمجية هي وظائف مستقلة تم تعديلها من الأمثلة المرفقة: تم إزالة رأس المشروع المثال وتأهيل مساحة الاسم، بينما تم الحفاظ على عمليات PDF. قم بتضمين رؤوس الملفات الموضحة مع كل وظيفة واستدعها من تطبيقك. وظائف المساعدة، عند الحاجة، مدرجة في نفس الكتلة.

مرّر مسار PDF الوجهة ك `outputFile`. معظم الدوال تنشئ نصها الخاص ولا تستخدم `inputFile`; الاستثناءات التي تقرأ النصوص أو الصور أو الخطوط موصوفة أدناه. تأكد من أن الخطوط المذكورة في كل مثال متاحة.

واجهات برمجة التطبيقات الرئيسية المستخدمة هنا هي [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/), [TextFormattingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/), [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/).

## تباعد السطر والمسافات بين الأحرف

### ضبط تباعد الأسطر

قراءة ملف lorem.txt من دليل الإدخال، مع نص احتياطي عندما يكون غير موجود. ضبط حجم الخط إلى 12 نقطة وقيمة تباعد الأسطر إلى 16 على الجزء.

1. أنشئ صفحة وتحميل `lorem.txt` أو استخدم النص الاحتياطي.
1. عيّن حجم خط الجزء إلى 12 نقطة و [LineSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) إلى 16.
1. أضف الجزء إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto loremPath = System::IO::Path::Combine(inputFile, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    auto textFragment = MakeObject<TextFragment>(text);
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_LineSpacing(16);
    page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

### قارن أوضاع التباعد بين الأسطر المعتمدة على الخط

قراءة HPSimplified.ttf و lorem.txt من inputDir. استخدم وضعي تباعد السطر FontSize و FullSize على جزأين؛ يحتوي lorem.txt على نص احتياطي، ولكن ملف الخط مطلوب.

1. أنشئ صفحة، افتح `HPSimplified.ttf`، و اقرأ `lorem.txt` أو استخدم النص الاحتياطي.
1. أنشئ مقطعين باستخدام الخط المحمَّل وقم بتكوين أحدهما بـ `FontSize` الوضع والآخر مع [FullSize](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/) الوضع.
1. أضف الجزأين إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSpecificCase(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fontFile = System::IO::Path::Combine(inputDir, String(u"HPSimplified.ttf"));
    auto loremPath = System::IO::Path::Combine(inputDir, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    {
        auto fontStream = System::IO::File::OpenRead(fontFile);
        auto font = FontRepository::OpenFont(fontStream, FontTypes::TTF);

        auto fragment1 = MakeObject<TextFragment>(text);
        fragment1->get_TextState()->set_Font(font);
        fragment1->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment1->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FontSize);
        page->get_Paragraphs()->Add(fragment1);

        auto fragment2 = MakeObject<TextFragment>(text);
        fragment2->get_TextState()->set_Font(font);
        fragment2->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment2->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FullSize);
        page->get_Paragraphs()->Add(fragment2);
    }

    document->Save(outputFile);
}
```

### ضبط تباعد الأحرف في المقاطع

استخدم المساعد makeCharacterSpacingFragment المضمن لإضافة ثلاثة مقاطع بقِيَم تباعد الأحرف 2.0، 1.0، و0.75 نقطة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع صفحة واحدة.
1. استخدم `makeCharacterSpacingFragment()` لإنشاء ثلاث شظايا بقيم تباعد 2.0، 1.0، و0.75 نقطة.
1. أضف جميع القطع الثلاثة إلى فقرات الصفحة.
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

static SharedPtr<TextFragment> makeCharacterSpacingFragment(float spacing)
{
    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(spacing);
    return fragment;
}

void CharacterSpacingUsingTextFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(2.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(1.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(0.75f));

    document->Save(outputFile);
}
```

### ضبط تباعد الأحرف داخل الفقرة

تطبيق قيمة تباعد الأحرف بمقدار نقطتين على جزء، وإلحاقه بمستطيل فقرة ذات تغليف بالكلمات، وعرضه باستخدام TextBuilder.

1. أنشئ صفحة وتكوين مستطيل فقرة يلتف النص فيه [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/).
1. اضبط [CharacterSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_characterspacing/) إلى نقطتين على مقطع نصي وإضافتها إلى الفقرة كسطر.
1. أضف الفقرة مع [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CharacterSpacingUsingTextParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(100, 700, 500, 750, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(2.0f);

    paragraph->AppendLine(fragment);
    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

## إنشاء قوائم

### إنشاء قائمة نصية مرقمة

أضف أرقاماً تبدأ من الواحد إلى أربعة عناصر نصية كبادئة، ثم ألحقها كسطور في فقرة نصية تغطيها التفافية للكلمة. علامات القائمة هي نصية، وليست عناصر قائمة معنوية مُوسومة.

1. أنشئ صفحة وتكوين التفاف النص [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/).
1. ضع الرقم التسلسلي في بداية كل عنصر من العناصر الأربعة، بدءًا من 1، وأضف كل عنصر في سطر مستقل.
1. أضف الفقرة مع [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (int i = 0; i < items->get_Length(); i++)
    {
        auto fragment =
            MakeObject<TextFragment>(String::Format(u"{0}", i + 1) + String(u". ") + items[i]);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### إنشاء قائمة نصية بنمط نقطي

أضف شرطة كبادئة لأربعة عناصر وألحقها بـ TextParagraph ملتف حول الكلمات. العلامات هي نص حرفي.

1. أنشئ صفحة وتكوين التفاف النص [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/).
1. أضف شرطة في بداية كل من العناصر الأربعة وضعها في سطر منفصل.
1. أضف الفقرة مع [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (auto item : items)
    {
        auto fragment = MakeObject<TextFragment>(String(u"- ") + item);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### إنشاء قائمة HTML مرقمة

قم بعرض قائمة مرتبة تحتوي على أربعة عناصر باستخدام HtmlFragment.

1. أنشئ صفحة وبناء [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) يحتوي على قائمة مرتبة بأربع عناصر.
1. أضف الجزء إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
void CreateNumberedListHtmlVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String htmlList = String(u"<ol><li>First item in the list</li>") +
                      String(u"<li>Second item with more text to demonstrate wrapping behavior.</li>") +
                      String(u"<li>Third item</li><li>Fourth item</li></ol>");
    page->get_Paragraphs()->Add(MakeObject<HtmlFragment>(htmlList));
    document->Save(outputFile);
}
```

### إنشاء قائمة نقطية في LaTeX

اعرض أربعة عناصر في بيئة itemize الخاصة بـ LaTeX باستخدام TeXFragment.

1. أنشئ صفحة وبناء [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) مع أربعة عناصر في `itemize` البيئة.
1. أضف الجزء إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{itemize}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{itemize}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

### إنشاء قائمة LaTeX مرقمة

اعرض أربعة عناصر في بيئة enumerate في LaTeX باستخدام TeXFragment.

1. أنشئ صفحة وبناء [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) مع أربعة عناصر في `enumerate` البيئة.
1. أضف الجزء إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{enumerate}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{enumerate}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

## الحواشي السفلية والحواشي النهائية

### إضافة حاشية

قم بإرفاق ملاحظة إلى TextFragment عبر FootNote، ثم أضف قطعة أخرى مع تمكين IsInLineParagraph.

1. أنشئ صفحة وإرفاق [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) إلى مقطع نصي عبر [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. أضف الجزء إلى الصفحة، ثم أضف جزء المتابعة باستخدام [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) مفعل.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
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

void AddFootnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    page->get_Paragraphs()->Add(textFragment);

    auto inlineText =
        MakeObject<TextFragment>(String(u" This is another text after footnote in the same paragraph."));
    inlineText->set_IsInLineParagraph(true);
    inlineText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    inlineText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(inlineText);

    document->Save(outputFile);
}
```

### تنسيق الحاشية السفلية

اعطِ الملاحظة حالة نص خاصة بها مع خط Times New Roman، حجم 10 نقاط، لون أمامي أحمر، ونمط مائل قبل إرفاقها بالجزء الرئيسي.

1. أنشئ صفحة ومقتطف نص للنص الرئيسي.
1. عيّن الملاحظة [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) إلى حجم 10 نقاط من تايمز نيو رومان بنص مائل أحمر.
1. عيّن الملاحظة إلى [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) وأضف الجزء إلى الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomTextStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);

    auto note = MakeObject<Note>(String(u"This is the footnote content with custom text style."));
    auto noteTextState = MakeObject<TextState>();
    noteTextState->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    noteTextState->set_FontSize(10);
    noteTextState->set_ForegroundColor(Color::get_Red());
    noteTextState->set_FontStyle(FontStyles::Italic);
    note->set_TextState(noteTextState);
    textFragment->set_FootNote(note);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### تعيين علامة حاشية سفلية مخصصة

أنشئ حاشية سفلية واضبط علامة النص إلى ثلاثة نجوم.

1. أنشئ صفحة وإرفاق [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) إلى الجزء الرئيسي عبر [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. عيّن الملاحظة `Text` علامة إلى ثلاث نجوم وأضف أجزاء النص إلى الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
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

void AddFootnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    textFragment->get_FootNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    auto anotherText = MakeObject<TextFragment>(String(u" This is another text without footnote."));
    anotherText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    anotherText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(anotherText);

    document->Save(outputFile);
}
```

### تنسيق فاصل الحاشية

قم بتعيين صفحة NoteLineStyle باستخدام GraphInfo منقط أحمر بسماكة نقطتين، ثم أضف جزأين مع الحواشي السفلية.

1. أنشئ صفحة وتكوين خط أحمر متقطع بنقطتين [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. عيّن إعدادات الخط إلى الصفحة [NoteLineStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. أضف مقطعي نص مع الحواشي إلى الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithCustomLineStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto graphInfo = MakeObject<GraphInfo>();
    graphInfo->set_LineWidth(2);
    graphInfo->set_Color(Color::get_Red());
    graphInfo->set_DashArray(MakeArray<int>({3}));
    graphInfo->set_DashPhase(1);
    page->set_NoteLineStyle(graphInfo);

    auto text1 = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    text1->set_FootNote(MakeObject<Note>(String(u"foot note for text 1")));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(String(u"This is yet another sample text with a footnote."));
    text2->set_FootNote(MakeObject<Note>(String(u"foot note for text 2")));
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### إضافة صورةً وجدولًا إلى هامش

اقرأ logo.jpg من دليل الإدخال. أنشئ مجموعة Paragraphs للملاحظة مع صورة بحجم 20 × 20 نقطة، ونص مضمّن، وجدول من صفّين، ثم أرفق الملاحظة بقطعة.

1. أنشئ صفحة تحتوي على مقطع نصي في المتن وتحضير [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/).
1. أضف صورة بحجم 20×20 نقطة من `logo.jpg`, نص مضمّن، وجدول من صفين إلى فقرات الملاحظة.
1. إرفق الملاحظة إلى جزء الجسم عبر [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithImageAndTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    page->get_Paragraphs()->Add(text);

    auto note = MakeObject<Note>();

    auto imageNote = MakeObject<Image>();
    imageNote->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    imageNote->set_FixHeight(20);
    imageNote->set_FixWidth(20);
    note->get_Paragraphs()->Add(imageNote);

    auto textNote = MakeObject<TextFragment>(String(u"This is the footnote content."));
    textNote->get_TextState()->set_FontSize(20);
    textNote->set_IsInLineParagraph(true);
    note->get_Paragraphs()->Add(textNote);

    auto table = MakeObject<Table>();
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,1"));
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,2"));
    note->get_Paragraphs()->Add(table);

    text->set_FootNote(note);
    document->Save(outputFile);
}
```

### إضافة حاشية نهائية

قم بإرفاق ملاحظة عبر EndNote وأضف خمس نسخ من lorem.txt من دليل الإدخال كمحتوى نصي. يتطلب هذا المثال ملف lorem.txt.

1. أنشئ صفحة وإرفاق [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) إلى الجزء الرئيسي عبر [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. اقرأ `lorem.txt` من دليل الإدخال وأضف خمس نسخ منه كنص أساسي.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

### تعيين علامة حاشية ختامية مخصصة

أرفق حاشية نهائية، واضبط علامة النص إلى ثلاثة نجوم، وأضف خمس نسخ من ملف lorem.txt من دليل الإدخال.

1. أنشئ صفحة وإرفاق [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) إلى الجزء الرئيسي عبر [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. عيّن الملاحظة `Text` علامة إلى ثلاث نجوم.
1. اقرأ `lorem.txt` وأضف خمس نسخ منه كنص أساسي.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    textFragment->get_EndNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

## التخطيط والتحكم في الصفحة

### بدء جدولًا في صفحة جديدة

إنشاء جدول مكوّن من خمسة صفوف وثلاثة أعمدة وضبط IsInNewPage قبل إضافته إلى فقرات الصفحة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع صفحة وتكوين جدول بثلاثة أعمدة وحدود الخلايا.
1. املأ خمسة صفوف وفعّل [IsInNewPage](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) على الطاولة.
1. أضف الجدول إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ForceNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String(u"150 150 150"));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));

    for (int i = 0; i < 5; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 1"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 2"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 3"));
    }

    table->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### دمج النص المضمن وصورة

قراءة logo.jpg من دليل الإدخال. إضافة مقطع نصي أولي، صورة مضمنة بحجم 30×30 نقطة، مقطع متابعة مضمنة، ومقطع نهائي يبدأ فقرة جديدة.

1. أنشئ صفحة وأضف جزء النص الافتتاحي.
1. حمّل `logo.jpg` كصورة بحجم 30×30 نقطة وتمكين [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) على الصورة وجزء المتابعة.
1. أضف الصورة والاستمرار، ثم أضف الجزء النهائي كفقرة جديدة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingInlineParagraphProperty(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment1 = MakeObject<TextFragment>(String(u"This is the first part of the paragraph. "));
    fragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment1->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment1);

    auto image = MakeObject<Image>();
    image->set_IsInLineParagraph(true);
    image->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    image->set_FixHeight(30);
    image->set_FixWidth(30);
    page->get_Paragraphs()->Add(image);

    auto fragment2 = MakeObject<TextFragment>(String(u"This is the second part of the same paragraph."));
    fragment2->set_IsInLineParagraph(true);
    fragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment2->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment2);

    auto fragment3 = MakeObject<TextFragment>(String(u"This is a new paragraph."));
    fragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment3->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment3);

    document->Save(outputFile);
}
```

### إنشاء PDF بعمودين

أضف سطرًا أفقيًا وعنوانًا، ثم ضع تسميةً توضيحية وخمس نسخ من lorem.txt داخل صندوق عائم ذو عمودين (FloatingBox). استخدم عرض أعمدة 230 نقطة وفجوة 5 نقاط.

1. اضبط هوامش الصفحة، أضف صفحة، وأدرج فاصلًا أفقيًا وعنوانًا.
1. اضبط [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) مع عمودين بطول 230 نقطة وفجوة قدرها 5 نقاط.
1. أضف التسمية وخمس نسخ من `lorem.txt` إلى الصندوق، ثم أضفه إلى الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateMultiColumnPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(40);
    document->get_PageInfo()->get_Margin()->set_Right(40);
    auto page = document->get_Pages()->Add();
    auto rule = MakeObject<Aspose::Pdf::Drawing::Graph>(500.0, 2.0);
    rule->get_Shapes()->Add(MakeObject<Aspose::Pdf::Drawing::Line>(MakeArray<float>({1, 2, 500, 2})));
    page->get_Paragraphs()->Add(rule);
    auto heading = MakeObject<TextFragment>(u"How to Steer Clear of Money Scams");
    heading->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    heading->get_TextState()->set_FontSize(18);
    page->get_Paragraphs()->Add(heading);
    auto box = MakeObject<FloatingBox>();
    box->get_ColumnInfo()->set_ColumnCount(2);
    box->get_ColumnInfo()->set_ColumnSpacing(u"5");
    box->get_ColumnInfo()->set_ColumnWidths(u"230 230");
    auto caption = MakeObject<TextFragment>(u"By A Googler (The Official Google Blog)");
    caption->get_TextState()->set_FontSize(8);
    caption->get_TextState()->set_LineSpacing(2);
    box->get_Paragraphs()->Add(caption);
    auto text = System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; ++i) box->get_Paragraphs()->Add(MakeObject<TextFragment>(text));
    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### محاذاة النص باستخدام إيقافات تبويب مخصصة

حدد الوقفات عند 100 و200 و300 نقطة باستخدام المحاذاة اليمنى والوسطية واليسرى مع القادة المتصلة والمتقطعة والنقطية. استخدم العنصر النائب #$TAB لمزامنة نص العنوان والبيانات.

1. أنشئ صفحة واستخدامها [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/) لتحديد نقاط التوقف عند 100 و 200 و 300 نقطة.
1. اضبط نقاط الوقف إلى المحاذاة اليمنى والوسطى واليسرى مع القادة الصلبة والشرطة والنقطية على التوالي.
1. أنشئ رأسًا وقطعات البيانات مع نقاط التبويب واستخدم `#$TAB` لمواءمة النص.
1. أضف القطع إلى فقرات الصفحة.
1. احفظ ملف PDF إلى `outputFile` مع [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomTabStops(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto tabStops = MakeObject<TabStops>();
    auto tabStop1 = tabStops->Add(100);
    tabStop1->set_AlignmentType(TabAlignmentType::Right);
    tabStop1->set_LeaderType(TabLeaderType::Solid);

    auto tabStop2 = tabStops->Add(200);
    tabStop2->set_AlignmentType(TabAlignmentType::Center);
    tabStop2->set_LeaderType(TabLeaderType::Dash);

    auto tabStop3 = tabStops->Add(300);
    tabStop3->set_AlignmentType(TabAlignmentType::Left);
    tabStop3->set_LeaderType(TabLeaderType::Dot);

    auto header =
        MakeObject<TextFragment>(String(u"This is an example of forming table with TAB stops"), tabStops);
    auto text0 = MakeObject<TextFragment>(String(u"#$TABHead1 #$TABHead2 #$TABHead3"), tabStops);
    auto text1 = MakeObject<TextFragment>(String(u"#$TABdata11 #$TABdata12 #$TABdata13"), tabStops);

    auto text2 = MakeObject<TextFragment>(String(u"#$TABdata21 "), tabStops);
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data22 ")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data23")));

    page->get_Paragraphs()->Add(header);
    page->get_Paragraphs()->Add(text0);
    page->get_Paragraphs()->Add(text1);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

## مواضيع النص ذات الصلة

- [العمل مع النص](/pdf/ar/cpp/working-with-text/)
- [إضافة نص إلى PDF باستخدام C++](/pdf/ar/cpp/add-text-to-pdf-file/)
- [إضافة تلميحات إلى نص PDF في C++](/pdf/ar/cpp/pdf-tooltip/)
- [استخدم FloatingBox لتخطيط PDF في C++](/pdf/ar/cpp/floating-box/)
- [استبدال النص في PDF باستخدام C++](/pdf/ar/cpp/replace-text-in-pdf/)
- [تدوير نص PDF في C++](/pdf/ar/cpp/rotate-text-inside-pdf/)
- [البحث واستخراج نص PDF في C++](/pdf/ar/cpp/search-and-get-text-from-pdf/)

لأنواع وأعضاء إضافية، راجع [مرجع API لـ Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/).
