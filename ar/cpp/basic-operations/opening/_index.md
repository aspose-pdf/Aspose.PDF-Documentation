---
title: فتح مستند PDF برمجيًا
linktitle: فتح PDF
type: docs
weight: 20
url: /ar/cpp/open-pdf-document/
description: فتح ملفات PDF في C++ من مسار أو تدفق أو ذاكرة وتحميل المستندات المحمية بكلمة مرور.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحميل ملفات PDF من المسارات، التدفقات، والذاكرة في C++
Abstract: تعلم كيفية فتح مستندات PDF من مسار ملف أو تدفق ملف أو الذاكرة باستخدام Aspose.PDF for C++. كما تقوم الأمثلة بتحميل الملفات المحمية بكلمة مرور وقراءة عدد صفحات المستند.
---

## فتح ملف PDF من ملف

1. مرّر مسار ملف الإدخال إلى [منشئ المستند](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. اقرأ عدد الصفحات باستخدام [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. اطبع عدد الصفحات.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocument(String path_infile)
{
    auto document = MakeObject<Document>(path_infile);
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## فتح ملف PDF من تدفق ملف

1. افتح تدفق قابل للقراءة باستخدام [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/).
1. مرر التدفق إلى [منشئ المستند](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. اقرأ عدد الصفحات باستخدام [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. اطبع عدد الصفحات.

```cpp
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

//Open existing PDF document from stream
void OpenDocumentStream(String path_infile)
{
    auto document = MakeObject<Document>(System::IO::File::OpenRead(path_infile));
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## فتح ملف PDF من الذاكرة

1. اقرأ ملف PDF المُدخل في مصفوفة بايت.
1. أنشئ [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) من مصفوفة البايت.
1. مرّر تدفق الذاكرة إلى [منشئ المستند](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. اقرأ عدد الصفحات باستخدام [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. اطبع عدد الصفحات.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocumentMemory(String path_infile)
{
    auto bytes = System::IO::File::ReadAllBytes(path_infile);
    auto document = MakeObject<Document>(MakeObject<System::IO::MemoryStream>(bytes));

    int countPages = document->get_Pages()->get_Count();
    std::cout << "Pages " << countPages << std::endl;
}
```

## فتح ملف PDF محمي بكلمة مرور

1. مرر مسار ملف الإدخال وكلمة المرور إلى الـ [منشئ المستند](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. اقرأ عدد الصفحات باستخدام [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. اطبع عدد الصفحات.
1. التقط [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) إذا كانت كلمة المرور غير صحيحة.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

// Open encrypted PDF document
void OpenDocumentWithPassword(String path_infile)
{
	const String OWNER_PASSWORD (u"ownerpassword");

    auto document = MakeObject<Document>(path_infile, OWNER_PASSWORD);
    int countPages = document->get_Pages()->get_Count();

    std::cout << "Pages " << countPages << std::endl;

}
```
