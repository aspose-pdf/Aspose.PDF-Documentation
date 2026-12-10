---
title: الترخيص والتقييم
linktitle: الترخيص والقيود
type: docs
weight: 50
url: /ar/cpp/licensing/
description: تقييم Aspose.PDF for C++، وفهم قيود التقييم، وتطبيق ترخيص من ملف أو تدفق.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تطبيق ترخيص على Aspose.PDF for C++
Abstract: قييم المكتبة مع قيود التجربة الموثقة أو تطبيق ترخيص قبل معالجة المستندات. تُظهر الأمثلة كيفية تحميل ترخيص من مسار ملف صريح أو من تدفق قابل للقراءة.
---

يمكن تقييم Aspose.PDF for C++ قبل الشراء. توضح وثائق التقييم ناتجًا مائيًا وتحديًا بأربعة عناصر معالجة كحد أقصى لكل مجموعة.

اطلب [رخصة مؤقتة](https://purchase.aspose.com/temporary-license/) عندما تحتاج إلى التقييم دون هذه القيود. انظر [خيارات التسعير والشراء](https://purchase.aspose.com/pricing/pdf/cpp/) للترخيص التجاري.

## تطبيق رخصة من ملف

1. أنشئ [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/) كائن.
1. استدعِ [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) مع مسار الرخصة قبل معالجة ملفات PDF.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## تطبيق ترخيص من تدفق

افتح ملف الترخيص كدفق قابل للقراءة ومرره إلى SetLicense().

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

استخدم مسارًا صريحًا لتجنب الاعتماد على البحث في دليل العمل. استخدم التهيئة نفسها لترخيص تم شراؤه أو ترخيص مؤقت.
