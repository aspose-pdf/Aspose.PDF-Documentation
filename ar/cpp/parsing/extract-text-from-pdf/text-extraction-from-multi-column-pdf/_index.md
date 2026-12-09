---
title: استخراج النص من ملفات PDF متعددة الأعمدة في C++
linktitle: استخراج النص من ملفات PDF متعددة الأعمدة
type: docs
weight: 30
url: /ar/cpp/text-extraction-from-multi-column-pdf/
description: استكشف تقليل حجم الخط وإعدادات مقياس الاستخراج للنص في تخطيطات PDF متعددة الأعمدة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: ضبط استخراج النص لتخطيطات PDF متعددة الأعمدة في C++
Abstract: استكشف تقليل حجم الخط والتنسيق النقي مع عامل المقياس لاستخراج نص PDF في Aspose.PDF for C++. تعرض الأمثلة كلا النهجين، ولكن يجب مراجعة ترتيب الاستخراج لكل مستند إدخال.
---

## استخراج النص بعد تقليل أحجام الخط

قم بضبط أحجام مقاطع النص في الذاكرة قبل استخراج النص من مستند تم إعادة تحميله.

تغيّر هذه التقنية المستند الوسيط. راجع ترتيب الاستخراج لمدخلاتك؛ المثال لا يضمن ترتيب الأعمدة الصحيح.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) ومعالجة جميع الصفحات.
1. اضرب حجم خط كل مقطع في قيمة reduceRatio.
1. احفظ المستند المعدل إلى تدفق ذاكرة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. أعد تحميل المستند من التدفق ومعالجته باستخدام [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. اكتب النص المستخرج إلى ملف الإخراج.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## استخراج النص بمعامل مقياس

قم بتكوين تنسيق النص النقي ومعامل مقياس دون تحرير مقاطع النص صراحةً.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) و [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) مع تنسيق Pure.
1. اضبط ScaleFactor إلى reduceRatio وتعيين خيارات الاستخراج.
1. عالج جميع الصفحات.
1. اكتب النص المستخرج إلى ملف الإخراج.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
