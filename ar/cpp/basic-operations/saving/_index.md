---
title: حفظ مستند PDF برمجيًا
linktitle: حفظ PDF
type: docs
weight: 30
url: /ar/cpp/save-pdf-document/
description: حفظ مستندات PDF في C++ إلى ملفات أو تدفقات وتحويل المستندات إلى PDF/A-3u باستخدام Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: حفظ ملفات PDF إلى ملفات أو تدفقات وتحويلها إلى PDF/A في C++
Abstract: تعلم كيفية حفظ تغييرات مستند PDF إلى ملف أو تدفق باستخدام Aspose.PDF for C++. مثال منفصل يحول ويحفظ المستند كـ PDF/A-3u.
---

استخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) لإبقاء التغييرات في ملف PDF.

## حفظ PDF إلى ملف

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة فارغة بـ [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. احفظ المستند المعدل إلى مسار الإخراج باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;



//Save PDF document
void SaveDocument(String path_infile, String path_outfile)
{
    // String for path name
    auto document = MakeObject<Document>(path_infile);
    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();
    document->Save(path_outfile);
}
```

## حفظ ملف PDF إلى دفق

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة فارغة بـ [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. افتح تدفق ملف قابل للكتابة باستخدام [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/).
1. مرر الدفق إلى [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


//Save PDF document to stream

void SaveDocumentStream(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);

    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();

    auto fileStream = System::IO::File::OpenWrite(path_outfile);
    document->Save(fileStream);
}
```

## تحويل وحفظ كـ PDF/A-3u

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) مع [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/).
1. حوّل المستند باستخدام [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>


using namespace System;

using namespace System;
using namespace Aspose::Pdf;


// Save PDF/A or PDF/X format

void SaveDocumentAsPDFx(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);
    auto options = MakeObject<PdfFormatConversionOptions>(Aspose::Pdf::PdfFormat::PDF_A_3U);
    document->Convert(options);
    document->Save(path_outfile);
}
```
