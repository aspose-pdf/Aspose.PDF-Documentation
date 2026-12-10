---
title: استيراد وتصدير بيانات نموذج PDF في C++
linktitle: استيراد وتصدير بيانات النموذج
type: docs
weight: 40
url: /ar/cpp/import-export-form-data/
description: تصدير واستيراد بيانات نموذج PDF بتنسيقات FDF و XFDF و XML باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تبادل بيانات AcroForm عبر FDF و XFDF و XML في C++
Abstract: تعلم كيفية نقل بيانات الحقول بين ملفات PDF وملفات البيانات الخارجية باستخدام Aspose.PDF for C++. تقوم الأمثلة بتصدير ثلاث صيغ واستيراد ملفات البيانات المطابقة قبل حفظ ملف PDF المحدث.
---

## تصدير بيانات النموذج إلى FDF

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. أنشئ تدفق إخراج قابل للكتابة.
1. استدعِ [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. أغلق التدفق والواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## تصدير بيانات النموذج إلى XFDF

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. أنشئ تدفق إخراج قابل للكتابة.
1. استدعِ [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. أغلق التدفق والواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## تصدير بيانات النموذج إلى XML

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. أنشئ تدفق إخراج قابل للكتابة.
1. استدعِ [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. أغلق التدفق والواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## استيراد بيانات النموذج من FDF

يتم حل ملف البيانات نسبةً إلى outputFile، وليس إلى inputFile.

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. افتح StudentInfoFormElectronic.fdf من دليل PDF الناتج.
1. استدعِ [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. احفظ ملف PDF المعدل إلى outputFile.
1. أغلق تدفق الإدخال والواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## استيراد بيانات النموذج من XFDF

يتم حل ملف البيانات نسبةً إلى outputFile، وليس إلى inputFile.

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. افتح StudentInfoFormElectronic.xfdf من دليل PDF الناتج.
1. استدعِ [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. احفظ ملف PDF المعدل إلى outputFile.
1. أغلق تدفق الإدخال والواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## استيراد بيانات النموذج من XML

مثال XML يغلق الدفق والواجهة بعد النجاح وعند التقاط System::Exception، ثم يعيد رمي الاستثناء.

1. أنشئ [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) واجهة لملف PDF المدخل.
1. افتح StudentInfoFormElectronic.xml من دليل PDF الناتج.
1. استدعِ [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) تشغيل [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) مع الدفق.
1. احفظ ملف PDF المعدل إلى outputFile.
1. أغلق تدفق الإدخال والواجهة.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
