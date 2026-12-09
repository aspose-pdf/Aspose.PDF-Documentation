---
title: إدارة بيانات XMP الوصفية للـ PDF في C++
linktitle: فئة PdfXmpMetadata
type: docs
weight: 130
url: /ar/cpp/pdfxmpmetadata-class/
description: إضافة وتحديث وإزالة وقراءة خصائص XMP وتسجيل مساحة أسماء بيانات تعريف مخصصة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة وتخصيص خصائص XMP للـ PDF في C++
Abstract: استخدم PdfXmpMetadata لكتابة خصائص XMP القياسية والمخصصة وتسجيل مساحة أسماء. مثال مرفق يقرأ الخصائص المتوقعة ويكتب تقريرًا نصيًا.
---

استخدام [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) لإضافة وتحديث وإزالة وقراءة خصائص XMP وتسجيل مساحة أسماء بيانات تعريف مخصصة.

يتوقع مثال القراءة المفاتيح القياسية والمخصصة التي تم إنشاؤها بواسطة AddXmpMetadata. ملف outputFile هو تقرير نصي وليس ملف PDF معدل.

المقاطع هي وظائف مثال مستقلة مع تضمينات SDK الخاصة بها ومساحات الأسماء النموذجية. قم بتكوين Aspose.PDF for C++ SDK، زوّد بموارد الإدخال المشار إليها في العينة، واختر مسارات إخراج قابلة للكتابة. تحتفظ الأمثلة بأسماء الحقول الأصلية، وفهارس الصفحات، والإحداثيات، والخيارات.

## سير عمل PdfXmpMetadata

- [إضافة بيانات تعريف XMP](#add-xmp-metadata)
- [الحصول على بيانات تعريف XMP](#get-xmp-metadata)

## إضافة بيانات تعريف XMP {#add-xmp-metadata}

تعيين الطوابع الزمنية القياسية وأداة الإنشاء، إزالة ModifyDate، وتسجيل وتحديث خاصية مخصصة.

1. أنشئ [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. أضف خاصية XMP باستخدام [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).
1. احذف خاصية XMP باستخدام [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).
1. سجّل مساحة الاسم المخصصة باستخدام [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).
1. تحديث قيمة البيانات الوصفية باستخدام [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).
1. احفظ ملف PDF الناتج باستخدام [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_XmpMetaData
```

## الحصول على بيانات تعريف XMP {#get-xmp-metadata}

قراءة مفاتيح XMP القياسية والمخصصة المتوقعة، طباعتها، وإنشاء تقرير نصي.

1. أنشئ [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اقرأ قيمة البيانات الوصفية باستخدام [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/).
1. اكتب القيم المجمعة إلى ملف النص الناتج.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_XmpMetaData
```
