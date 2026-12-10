---
title: فحص الخطوط في ملف PDF باستخدام C++
linktitle: استخراج الخطوط من ملف PDF
type: docs
weight: 30
url: /ar/cpp/extract-fonts-from-pdf/
description: قائمة بأسماء الخطوط المستخدمة في مستند PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قائمة بأسماء الخطوط المستخدمة في مستندات PDF باستخدام C++
Abstract: تعلم كيفية استرداد مجموعة خطوط مستند PDF باستخدام Aspose.PDF for C++. استخدم GetAllFonts() و FontName لقائمة أسماء الخطوط دون تصدير ملفات الخطوط المضمَّنة.
---

قائمة بأسماء الخطوط المستخدمة في مستند PDF باستخدام Aspose.PDF for C++.

## قائمة بأسماء خطوط المستند

فحص مجموعة خطوط المستند وطباعة كل اسم.

القائمة في المثال تعرض أسماء الخطوط؛ لا يقوم بحفظ ملفات الخطوط المدمجة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ GetAllFonts() عبر أدوات خطوط المستند.
1. مرّ على [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) الكائنات وقراءة FontName.
1. اطبع كل اسم خط.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
