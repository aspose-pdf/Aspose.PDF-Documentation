---
title: "إزالة المرفقات من مستند PDF باستخدام C++"
linktitle: "إزالة المرفقات من مستند PDF"
type: docs
weight: 30
url: /ar/cpp/removing-attachment-from-an-existing-pdf/
description: "إزالة ملف مضمّن واحد باستخدام مفتاح تجميعه أو حذف جميع الملفات المضمّنة من PDF باستخدام Aspose.PDF for C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "حذف ملف مضمّن واحد أو جميع الملفات المضمّنة من PDF في C++"
Abstract: "استخدم DeleteByKey لإزالة ملف محدد من مجموعة الملفات المضمّنة. لإفراغ المجموعة، استدعِ Delete دون وسائط، ثم احفظ ملف PDF."
---

مرّر مسار ملف PDF الأصلي في `inputFile` ومسارًا مختلفًا في `outputFile` للحفاظ على الملف الأصلي.

## إزالة مرفق واحد باستخدام المفتاح

استخدم المفتاح الذي حدّدته عند إضافة الملف. قد يختلف هذا المفتاح عن اسم الملف الذي تعيده الدالة [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. افتح `inputFile` باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) للوصول إلى [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) الخاصة بالمستند.
1. مرّر `rfc822.txt` إلى [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) لإزالة الإدخال الذي يحمل ذلك المفتاح.
1. احفظ PDF المُحدَّث في `outputFile` باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## إزالة جميع الملفات المضمنة

1. افتح `inputFile` باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) للوصول إلى [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) الخاصة بالمستند.
1. استدعِ [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) بدون وسائط لإزالة كل إدخال في المجموعة.
1. احفظ الـ PDF المحدث إلى `outputFile` باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## مواضيع ذات صلة بالمرفقات

- [العمل مع مرفقات PDF](/pdf/ar/cpp/attachments/)
- [إضافة مرفق إلى مستند PDF](/pdf/ar/cpp/add-attachment-to-pdf-document/)
- [استخراج المرفقات من مستند PDF](/pdf/ar/cpp/extract-attachment/)
- [إنشاء حزم PDF وإدارتها](/pdf/ar/cpp/portfolio/)
