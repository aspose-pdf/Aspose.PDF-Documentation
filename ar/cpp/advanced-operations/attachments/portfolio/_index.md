---
title: "إنشاء حزم PDF وإدارتها باستخدام C++"
linktitle: "إنشاء حزم PDF وإدارتها"
type: docs
weight: 20
url: /ar/cpp/portfolio/
description: "أنشئ حزمة PDF تضم ملفات Excel وWord وPNG أو أزل جميع الملفات من حزمة موجودة باستخدام C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "تجميع الملفات في حزمة PDF باستخدام C++"
Abstract: "أنشئ مجموعة وأضف إليها مواصفات كل ملف مصدر ووصفه. يوضّح المثال الثاني كيفية إزالة جميع الملفات من حزمة موجودة وحفظ النتيجة."
---

تجمع حزمة PDF الملفات المرتبطة في ملف PDF واحد مع الحفاظ على تنسيقاتها الأصلية. استخدم [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) لإنشاء حزمة أو إزالة محتوياتها.

## إنشاء حزمة PDF

ضع `sample_excel.xlsx`، `sample_word.docx`، و`sample_image.png` في `inputDir` قبل تشغيل هذا المثال.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) فارغًا.
1. أنشئ [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) وعيّنها للمستند باستخدام [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. لكل اسم ملف، استخدم [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) لبناء المسار في `inputDir` وأنشئ [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) من ذلك المسار.
1. عيّن الوصف المقابل باستخدام [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. استرجع الحزمة باستخدام [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) واستدعِ [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) لإضافة مواصفات الملف.
1. بعد إضافة جميع الملفات الثلاثة، احفظ الحزمة إلى `outputFile` باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## إزالة جميع الملفات من حزمة PDF

استخدم الحزمة التي تم إنشاؤها في المثال السابق أو مرّر حزمة PDF أخرى كـ `inputFile`.

1. افتح الحزمة باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) لاسترجاع [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) الخاصة بالحزمة.
1. استدعِ [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) بدون معاملات لإزالة جميع الملفات من الحزمة.
1. احفظ الـ PDF المحدث إلى `outputFile` باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## مواضيع ذات صلة بالمرفقات

- [العمل مع مرفقات PDF](/pdf/ar/cpp/attachments/)
- [إضافة مرفق إلى مستند PDF](/pdf/ar/cpp/add-attachment-to-pdf-document/)
- [استخراج المرفقات من مستند PDF](/pdf/ar/cpp/extract-attachment/)
- [إزالة المرفقات من مستند PDF](/pdf/ar/cpp/removing-attachment-from-an-existing-pdf/)
