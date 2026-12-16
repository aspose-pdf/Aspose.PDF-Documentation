---
title: "استخراج المرفقات من مستند PDF باستخدام C++"
linktitle: "استخراج المرفقات من مستند PDF"
type: docs
weight: 50
url: /ar/cpp/extract-attachment/
description: "تعرّف على كيفية استخراج ملف مضمّن بالاسم وفحص بياناته الوصفية وحفظ ملف من تعليق توضيحي لمرفق في PDF باستخدام C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "حفظ مرفقات PDF وقراءة البيانات الوصفية للملفات باستخدام C++"
Abstract: "ابحث عن ملف محدد في مجموعة الملفات المضمّنة أو احفظ جميع الملفات في مجلد. يوضّح مثال آخر كيفية استخراج أول ملف مرفق بالصفحة 1."
---

استخدم [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) لاستخراج مرفقات المستند. إذا كان الملف مرفقًا بصفحة معينة، فاقرأ التعليقات التوضيحية على تلك الصفحة.

مرّر مسار ملف PDF في `inputFile`. حدّد مسارًا قابلًا للكتابة في `outputFile` أو مجلدًا موجودًا في `outputDir`. إذا تطابقت أسماء الملفات، فقد يحلّ ملف محلّ آخر عند الحفظ.

## استخراج مرفق محدد بالاسم

يحفظ هذا المثال أول مرفق اسمه `rfc822.txt` في `outputFile`.

1. افتح `inputFile` باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على مواصفات الملفات التي تُرجعها [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. قارن [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) مع `rfc822.txt` لكل مدخل.
1. للتطابق الأول، أنشئ `outputFile` باستخدام [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) وانسخ الدفق الذي تُرجعه [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) إليه باستخدام [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/).
1. استدعِ [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) على دفق الإخراج ثم اخرج من الدالة. إذا لم يتطابق أي اسم، ألقِ استثناء `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## استخراج جميع المرفقات وعرض بياناتها الوصفية

يحفظ المثال التالي كل ملف مضمّن في `outputDir` ويطبع بياناته الوصفية في وحدة التحكم.

1. افتح `inputFile` باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) وعالج كل [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) في المجموعة.
1. اقرأ الاسم باستخدام [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). إذا كان فارغًا، جرّب [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). إذا كان كلاهما فارغًا، أنشئ اسمًا مثل `attachment_1.bin`.
1. اطبع الاسم المختار جنبًا إلى جنب مع الوصف من [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) ونوع MIME من [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. إذا أعاد [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) كائنًا من نوع [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/)، اطبع تاريخ الإنشاء وتاريخ التعديل والحجم باستخدام [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/)، [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/)، و[get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. استخدم [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) للحصول على اسم الملف دون مسار المجلد. إذا كان الاسم فارغًا أو يساوي `.` أو `..`، فأنشئ اسمًا بديلًا. استخدم [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) لإنشاء المسار في `outputDir`.
1. أنشئ ملف الإخراج باستخدام [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). استخدم [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) لنسخ محتويات الدفق الذي تعيده [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) إلى الملف، ثم استدعِ [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) على دفق الإخراج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## استخراج ملف من تعليق توضيحي لمرفق

يقوم [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) بربط ملف بموقع على صفحة PDF. لاسترجاع الملف، اقرأ التعليقات التوضيحية على تلك الصفحة.

يفحص هذا المثال الصفحة 1 فقط. للصفحات التي تحتوي على أنواع مختلطة من التعليقات التوضيحية، تحقق من نوع التعليق قبل استدعاء `ExplicitCast`.

1. افتح `inputFile` باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انتقل إلى الصفحات باستخدام [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) وحدّد الصفحة 1 باستخدام [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. استدعِ [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) ومرّ على عناصر المجموعة [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. استخدم `ExplicitCast` لتحويل التعليق التوضيحي إلى [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/). إذا كانت النتيجة null، فانتقل إلى التعليق التالي.
1. استدعِ [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) لاسترجاع [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). استخرج الاسم الأساسي من [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) باستخدام [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/).
1. أضف البادئة `extracted-` إلى اسم الملف، ثم استخدم [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) لإنشاء المسار في `outputDir`.
1. أنشئ ملف الإخراج باستخدام [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). استخدم [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) لنسخ محتويات الدفق الذي تعيده [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) إلى الملف، ثم استدعِ [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) على دفق الإخراج.
1. اخرج من الدالة بعد حفظ الملف الأول. إذا انتهت الحلقة دون حفظ ملف، اطبع رسالة.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## مواضيع ذات صلة بالمرفقات

- [العمل مع مرفقات PDF](/pdf/ar/cpp/attachments/)
- [إضافة مرفق إلى مستند PDF](/pdf/ar/cpp/add-attachment-to-pdf-document/)
- [إزالة المرفقات من مستند PDF](/pdf/ar/cpp/removing-attachment-from-an-existing-pdf/)
- [إنشاء حزم PDF وإدارتها](/pdf/ar/cpp/portfolio/)
