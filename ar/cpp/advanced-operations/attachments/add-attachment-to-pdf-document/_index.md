---
title: "إضافة مرفق إلى مستند PDF باستخدام C++"
linktitle: "إضافة مرفق إلى مستند PDF"
type: docs
weight: 10
url: /ar/cpp/add-attachment-to-pdf-document/
description: "تضمين مستند Word في PDF موجود باستخدام Aspose.PDF for C++ واستخدام اسم الملف الخاص به كمفتاح للمجموعة."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "إرفاق مستند Word بملف PDF باستخدام C++"
Abstract: "أنشئ مواصفات الملف بتحديد مساره ووصفه. أضفها إلى مجموعة الملفات المضمّنة، ثم احفظ ملف PDF المحدّث."
---

لإرفاق ملف بمستند PDF، أضفه إلى مجموعة الملفات المضمّنة في المستند. مرّر مسار المستند الأصلي في `inputFile` ومسار المستند الجديد في `outputFile`.

يُرفق المثال التالي `sample_word.docx` بملف PDF موجود مسبقًا. ضع مستند Word في نفس الدليل الذي يوجد فيه ملف PDF المُدخل.

1. افتح `inputFile` باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استخدم [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) لتحديد دليل ملف PDF. أضف `sample_word.docx` باستخدام [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/).
1. أنشئ [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) يحتوي على مسار مستند Word ووصف له.
1. استرجِع [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) باستخدام [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). ثم استدعِ [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) باستخدام الاسم الذي تم إرجاعه بواسطة [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) كمفتاح، ومواصفات الملف كقيمة.
1. احفظ PDF المُحدَّث في `outputFile` باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## مواضيع ذات صلة بالمرفقات

- [العمل مع مرفقات PDF](/pdf/ar/cpp/attachments/)
- [استخراج المرفقات من مستند PDF](/pdf/ar/cpp/extract-attachment/)
- [إزالة المرفقات من مستند PDF](/pdf/ar/cpp/removing-attachment-from-an-existing-pdf/)
- [إنشاء حزم PDF وإدارتها](/pdf/ar/cpp/portfolio/)
