---
title: استخراج بيانات AcroForm في C\u002B\u002B
linktitle: استخراج البيانات من AcroForm
type: docs
weight: 50
url: /ar/cpp/extract-data-from-acroform/
description: قراءة حقول نموذج PDF وتصدير القيم إلى XML أو FDF أو XFDF أو ملف بنمط JSON باستخدام Aspose.PDF for C\u002B\u002B.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة وتصدير قيم حقول نموذج PDF في C\u002B\u002B
Abstract: تعلم كيفية قراءة أسماء حقول AcroForm والقيم باستخدام Aspose.PDF for C++. تقوم الأمثلة بتصدير بيانات النموذج إلى XML وFDF وXFDF، وتكتب قيم الحقول إلى ملف بصيغة JSON.
---

قراءة حقول نموذج PDF وتصدير القيم إلى XML أو FDF أو XFDF أو ملف بنمط JSON باستخدام Aspose.PDF for C\u002B\u002B.

## قراءة أسماء الحقول والقيم

اطبع الاسم الجزئي والقيمة لكل حقل نموذج.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على حقول نموذج المستند.
1. مرّ على الحقول وقراءة PartialName و Value.
1. اطبع كل اسم و value.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## تصدير بيانات النموذج إلى XML

اكتب بيانات النموذج إلى تدفق إخراج XML.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة من ملف الإدخال.
1. افتح تدفق إخراج قابل للكتابة.
1. استدعِ [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. أغلق تدفق الإخراج.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## تصدير بيانات النموذج إلى FDF

اكتب بيانات النموذج إلى تدفق إخراج FDF.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة من ملف الإدخال.
1. افتح تدفق إخراج قابل للكتابة.
1. استدعِ [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. أغلق تدفق الإخراج.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## تصدير بيانات النموذج إلى XFDF

اكتب بيانات النموذج إلى تدفق إخراج XFDF.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة من ملف الإدخال.
1. افتح تدفق إخراج قابل للكتابة.
1. استدعِ [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. أغلق تدفق الإخراج.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## تصدير قيم الحقول إلى ملف بنمط JSON

إنشاء كائن يربط أسماء الحقول بالقيم وكتابته بجانب ملف PDF الإدخالي.

تقوم الأداة المساعدة فقط بهروب الشرطات العكسية وعلامات الاقتباس. القيم التي تحتوي على أحرف تحكم مثل أسطر جديدة تحتاج إلى هروب JSON إضافي. المثال يكتب فوق مسار إخراج JSON المستنتج.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة من ملف الإدخال.
1. اقرأ أسماء الحقول واسترجاع كل قيمة باستخدام [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. الهروب من الشرطات المائلة العكسية وعلامات الاقتباس باستخدام المساعد المزوَّد
1. أنشئ نص الكائن باستخدام StringBuilder
1. احفظ النص إلى inputFile + .json

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
