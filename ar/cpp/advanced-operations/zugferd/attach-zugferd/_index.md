---
title: إرفاق ملف XML لفاتورة ZUGFeRD إلى ملف PDF
linktitle: إرفاق ZUGFeRD إلى PDF
type: docs
weight: 10
url: /ar/cpp/attach-zugferd/
description: إرفاق ملف XML الفاتورة إلى ملف PDF في C++, وتكوين بيانات التعريف للملف المرتبط، وتحويل المستند إلى PDF/A-3A.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إرفاق ملف XML للفاتورة مع بيانات التعريف للملف المرتبط في C++
Abstract: تعلم كيفية تضمين ملف XML للفاتورة الموجود في PDF باستخدام Aspose.PDF for C++. قم بتكوين نوع MIME للمرفق وعلاقة الملف المرتبط، ثم حوّل المستند إلى PDF/A-3A.
---

تضمين فاتورة XML موجودة في PDF باستخدام Aspose.PDF for C++. يحدد المثال نوع MIME للمرفق وعلاقة الملف المرتبط، يضيف XML إلى المستند، ويحول النتيجة إلى PDF/A-3A.

## إرفاق XML الفاتورة وتحويله إلى PDF/A-3A

قدِّم فاتورة PDF موجودة وبيانات XML الخاصة بها. قم بتكوين مشروعك لتضمين وربط Aspose.PDF for C++, وأنشئ دليل الإخراج قبل تشغيل الدالة.

1. افتح ملف PDF المصدر كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) مع مسار ملف XML ووصف.
1. عيّن نوع MIME إلى text/xml على [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. اضبط [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) إلى Alternative.
1. أضف المرفق باستخدام [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) باستخدام المفتاح factur.
1. استخرج مسار سجل التحويل من مسار ملف الإخراج.
1. استدعِ [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) مع [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) تعيين إلى PDF_A_3A و [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) تعيين إلى حذف.
1. احفظ ملف PDF الناتج باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```


