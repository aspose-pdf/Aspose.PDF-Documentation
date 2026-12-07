---
title: العمل مع بيانات تعريف ملف PDF في C++
linktitle: بيانات تعريف ملف PDF
type: docs
weight: 200
url: /ar/cpp/pdf-file-metadata/
description: قراءة وتحديث معلومات مستند PDF، وتسجيل بادئات مساحة أسماء XMP، وتعيين قيم XMP باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: الحصول على وتعيين خصائص مستند PDF وبيانات تعريف XMP في C++
Abstract: تعلم كيفية قراءة وتحديث حقول معلومات PDF مثل المؤلف، العنوان، الكلمات المفتاحية، التواريخ، وغيرها باستخدام Aspose.PDF for C++. كما تقوم الأمثلة بتسجيل بادئة مساحة اسم XMP وإضافة قيم الطابع الزمني والسلاسل عبر XmpValue.
---

تغطي هذه الصفحة الأمثلة الأربعة المقدمة لقراءة معلومات الملف، وتسجيل بادئة مساحة اسم XMP، وتحديث الخصائص القياسية، وإضافة قيم XMP.

استخدام [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) لحقول مثل المؤلف، العنوان، الموضوع، الكلمات المفتاحية، والتواريخ. استخدم [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) لخصائص XMP وتغليف قيم C++ في [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

قم بتكوين مشروعك لتضمين وربط Aspose.PDF for C++، وزود ملف PDF إدخال، وأنشئ دلائل الإخراج قبل استدعاء الأمثلة. تقتصر المقاطع على إهمال تضمين ملف pdf-file-metadata.h الخاص بالمشروع. تقوم دالة القراءة بطباعة المعلومات دون حفظ ملف؛ كل دالة كتابة تقبل مسار الإخراج الخاص بها.

## احصل على معلومات ملف PDF

اقرأ معلومات المستند القياسية وطبع القيم دون تعديل ملف PDF.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انتقل إلى خاصته [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) من خلال get_Info().
1. اقرأ Author و CreationDate و Keywords و ModDate و Subject و Title.
1. اطبع القيم إلى وحدة التحكم.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## تعيين بيانات XMP الوصفية باستخدام بادئة مساحة الاسم

سجّل بادئة xmp لمساحة الاسم Adobe XMP وأضف طابع تعديل زمني.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. الوصول [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) واستدعي [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) مع بادئة xmp ومسار URI للمساحة الاسمية.
1. احصل على الحالي [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) وقم بتنسيقه باستخدام تنسيق round-trip o.
1. لف الطابع الزمني المنسق داخل [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) واستدعي [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) لـ xmp:ModifyDate.
1. احفظ ملف PDF المحدث باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## تعيين معلومات ملف PDF

قم بتحديث حقول معلومات المستند واحفظ ملف PDF منفصل كإخراج.

يعين المثال الوقت الحالي لكل من CreationDate و ModDate، مستبدلاً أي تاريخ إنشاء موجود. قم بتعديل هذه الإسنادات إذا كنت بحاجة إلى الاحتفاظ بالتاريخ الأصلي.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) والوصول إلى [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).
1. احصل على الوقت الحالي باستخدام [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. عيّن المؤلف، CreationDate، Keywords، ModDate، Subject، والعنوان.
1. عيّن Producer و Creator.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) وطباعة مسار الإخراج.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## تعيين قيم خصائص XMP

إضافة تاريخ إنشاء العينة، والاسم المستعار، والخاصية المخصصة إلى بيانات تعريف PDF.

يحتفظ المثال باسم xmp:CustomProperty المقدم. اعتبره بيانات تطبيق عينة بدلاً من خاصية XMP قياسية.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. الوصول [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) من خلال get_Metadata().
1. تغليف الحالي [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) سلسلة round-trip في [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) وأضف xmp:CreateDate.
1. أضف xmp:Nickname و xmp:CustomProperty باستخدام [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) سلاسل.
1. احفظ ملف PDF المحدث باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) وطباعة مسار الإخراج.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
