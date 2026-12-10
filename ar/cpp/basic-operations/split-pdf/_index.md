---
title: تقسيم ملفات PDF في C++
linktitle: تقسيم ملفات PDF
type: docs
weight: 60
url: /ar/cpp/split-pdf/
description: قسم ملف PDF إلى ملفات منفصلة بصفحة واحدة في C++ باستخدام Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير كل صفحة من PDF إلى ملف منفصل في C++
Abstract: تعلم كيفية تقسيم ملف PDF إلى مستندات فردية بصفحة واحدة باستخدام Aspose.PDF for C++. قم بنسخ كل صفحة مصدر إلى وثيقة جديدة واحفظها باسم ملف فريد، مع الإبلاغ عن أخطاء الصفحات أثناء استمرار المعالجة.
---

تصدير كل صفحة من PDF إلى ملفها الخاص للمراجعة أو المعالجة الإضافية.

## قسّم ملف PDF إلى ملفات صفحة واحدة

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)، بدءًا من الفهرس 1.
1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) لكل صفحة.
1. انسخ الصفحة الأصلية إلى المستند الجديد باستخدام [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. احفظ كل مستند باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) استخدام اسم فريد مثل page_1.pdf.
1. الإبلاغ عن أي أخطاء معالجة الصفحات والمتابعة مع الصفحات المتبقية.

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
