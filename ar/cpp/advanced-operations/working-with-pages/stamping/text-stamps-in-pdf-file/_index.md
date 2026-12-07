---
title: إضافة طوابع نصية إلى PDF في C++
linktitle: طوابع النص
type: docs
weight: 110
url: /ar/cpp/text-stamps-in-the-pdf-file/
description: إضافة طابع نصي إلى صفحة PDF وتكوين الخط واللون والموضع والدوران باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: الموضع، الدوران، وتنسيق طوابع النص PDF في C++
Abstract: اعرف كيفية إضافة TextStamp إلى صفحة PDF باستخدام Aspose.PDF for C++. قم بتكوين الخط واللون والموضع ووضع الخلفية والدوران للطابع قبل الحفظ.
---

إضافة طابع نصي إلى صفحة PDF وتكوين الخط واللون والموضع والدوران باستخدام Aspose.PDF for C++.

## إضافة طابع نصي منسق

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) تحتوي على طباعة عينة.
1. عيّن وضع الخلفية، الموضع، وتدوير بزاوية 90 درجة.
1. استخدم [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) لاختيار Arial وتكوين حالة نص الطباعة.
1. استدعِ [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) في الصفحة 1.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
