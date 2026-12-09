---
title: استخراج بيانات نموذج PDF في C++
linktitle: استخراج AcroForm
type: docs
weight: 30
url: /ar/cpp/extract-form/
description: قراءة قيم حقول نموذج PDF وتصدير كائن JSON من الاسم إلى القيمة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة قيم AcroForm وتصدير بيانات الحقول إلى JSON في C++
Abstract: تعلم كيفية تعداد أسماء الحقول واسترجاع القيم عبر واجهة Form في Aspose.PDF for C\u002B\u002B. مثال JSON يهرب السلاسل، بينما نقطة الدخول الثانية تفوض إلى نفس التنفيذ.
---

قراءة قيم حقول نموذج PDF وتصدير كائن JSON من الاسم إلى القيمة باستخدام Aspose.PDF for C++.

## طباعة أسماء الحقول والقيم

معامل outputFile غير مستخدم؛ يتم طباعة النتائج إلى وحدة التحكم.

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. مرّ على أسماء الحقول.
1. استدعِ [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) لكل اسم اطبع القيمة.
1. اطبع عدد الحقول وأغلق Facade.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## تصدير قيم الحقول كـ JSON

يقوم هذا بتصدير الأسماء والقيم، وليس تعريفات الحقول بالكامل، أو هندسة الأدوات، أو إعدادات المظهر.

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. عرّف المساعد الذي يتعامل مع هروب علامات الاقتباس، والشرطة المائلة الخلفية، والأحرف التحكمية.
1. مرّ على FieldNames واسترجاع كل قيمة باستخدام [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. أنشئ كائن JSON حيث تقوم الخصائص بربط أسماء الحقول بقيم نصية.
1. اكتب نص JSON إلى outputFile وأغلق الواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## استخدام نقطة الدخول المفوضة للـ JSON

على الرغم من لاحقة Doc، لا يستخدم هذا الغلاف واجهة برمجة تطبيقات لتسلسل JSON معتمدة على المستند بشكل منفصل.

1. احتفظ بإعلان وتنفيذ ExtractFormFieldsToJson() متاحًا.
1. استدعِ ExtractFormFieldsToJsonDoc() مع مسارات PDF الإدخال وإخراج JSON.
1. دعه يفوض إلى مُصدر JSON السابق.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
